> Prompt: Say you were making a Jellyfin alternative. With [all this](../media-processing.md) in mind, could you do the whole thing as server-side Effect-TS or would it be helpful to bring in Rust for parts of it?

(A Jellyfin alternative is a **media server** — it involves transcoding, streaming protocols, library scanning, metadata management, user auth, subtitle handling, hardware acceleration, and more. The question is where Effect-TS shines and where it hits real walls.)

# Building a Jellyfin Alternative: Effect-TS + Rust Architecture

The honest answer is: **you'd want both**, and the boundary between them is surprisingly clear-cut.

## The Fundamental Split

```
┌─────────────────────────────────────────────────────┐
│                  Application Layer                    │
│         (Effect-TS — this is most of the app)        │
│                                                       │
│  • HTTP/API server          • Library management      │
│  • Auth & sessions          • Metadata fetching       │
│  • Stream orchestration     • Subtitle processing     │
│  • Client negotiation       • Watch state / sync      │
│  • Job scheduling           • Plugin system           │
│  • HLS/DASH manifest        • Database access         │
│    generation                                         │
├─────────────────────────────────────────────────────┤
│               Performance-Critical Core               │
│               (Rust, exposed via FFI/IPC)             │
│                                                       │
│  • Transcoding pipeline     • HDR tone mapping        │
│  • Hardware accel (VAAPI,   • Audio normalization     │
│    NVENC, QSV)              • Thumbnail/preview       │
│  • Blurhash generation        sprite generation       │
│  • Media probe/analysis     • Image processing        │
│  • Intro/credits detection  • File system watchers    │
│    (audio fingerprinting)     (high-perf inotify)     │
└─────────────────────────────────────────────────────┘
```

Let me explain **why** this split exists and isn't just aesthetic preference.

---

## What Effect-TS Is Genuinely Great At Here

### 1. The API & Orchestration Layer (80%+ of the codebase)

A media server is, fundamentally, a **complex web application** with lots of concurrent state management. This is Effect's home turf:

```typescript
import { Effect, Stream, Schedule, Queue, Layer, Duration } from "effect"
import { HttpRouter, HttpServer } from "@effect/platform"

// Stream negotiation — deciding WHAT to send to a client —
// is complex business logic, not a performance bottleneck
const negotiateStream = (
  mediaId: string,
  clientCapabilities: ClientProfile
): Effect.Effect<StreamDecision, MediaError, MediaLibrary | TranscodeService> =>
  Effect.gen(function* () {
    const library = yield* MediaLibrary
    const transcoder = yield* TranscodeService

    const mediaInfo = yield* library.probe(mediaId)

    // Can the client direct-play this file?
    const directPlay = canDirectPlay(mediaInfo, clientCapabilities)
    if (directPlay) {
      return StreamDecision.DirectStream({ path: mediaInfo.path })
    }

    // Can we direct-stream (remux without transcoding)?
    const directStream = canDirectStream(mediaInfo, clientCapabilities)
    if (directStream) {
      return StreamDecision.Remux({
        path: mediaInfo.path,
        container: clientCapabilities.preferredContainer,
      })
    }

    // We need to transcode — pick the best profile
    const profile = yield* selectTranscodeProfile(
      mediaInfo,
      clientCapabilities
    )

    // Start or join an existing transcode session
    const session = yield* transcoder.getOrCreate(mediaId, profile)

    return StreamDecision.Transcode({ session })
  })
```

This kind of decision logic is **where Jellyfin's actual bugs live** — incorrect codec negotiation, subtitle format mismatches, audio channel mapping errors. Effect's typed errors and dependency injection make this dramatically more reliable:

```typescript
// Every error case is tracked in the type system
type StreamError =
  | { _tag: "MediaNotFound"; id: string }
  | { _tag: "ProbeFailure"; path: string; reason: string }
  | { _tag: "TranscodeUnavailable"; codec: string }
  | { _tag: "HardwareAccelFailed"; device: string; fallback: boolean }
  | { _tag: "SubtitleExtractionFailed"; stream: number }
```

### 2. HLS/DASH Manifest Generation & Segment Serving

This is pure application logic — generating M3U8 playlists, tracking which segments are ready, serving them with correct byte ranges:

```typescript
const hlsPlaylist = (
  session: TranscodeSession
): Effect.Effect<string, StreamError> =>
  Effect.gen(function* () {
    const segments = yield* session.getAvailableSegments()
    const targetDuration = Math.ceil(
      Math.max(...segments.map((s) => s.duration))
    )

    const lines = [
      "#EXTM3U",
      `#EXT-X-TARGETDURATION:${targetDuration}`,
      "#EXT-X-VERSION:3",
      `#EXT-X-MEDIA-SEQUENCE:${segments[0]?.index ?? 0}`,
      ...segments.flatMap((seg) => [
        `#EXTINF:${seg.duration.toFixed(6)},`,
        `/api/stream/${session.id}/segment/${seg.index}.ts`,
      ]),
      ...(session.isComplete ? ["#EXT-X-ENDLIST"] : []),
    ]

    return lines.join("\n")
  })
```

### 3. Library Scanning & Metadata Orchestration

Scanning a media library involves walking the filesystem, probing files, fetching metadata from TMDb/TVDB, downloading artwork, and updating a database — all with concurrency control, rate limiting, and error recovery:

```typescript
const scanLibrary = (
  libraryPath: string
): Stream.Stream<ScanEvent, ScanError, FileSystem | MetadataService | Db> =>
  discoverMediaFiles(libraryPath).pipe(
    // Probe files with bounded concurrency
    Stream.mapEffect(
      (file) => probeMediaFile(file),
      { concurrency: 4 }
    ),

    // Fetch metadata — rate-limited to respect API limits
    Stream.mapEffect(
      (probed) => fetchMetadata(probed).pipe(
        Effect.retry(
          Schedule.exponential(Duration.seconds(1)).pipe(
            Schedule.compose(Schedule.recurs(3))
          )
        )
      ),
      { concurrency: 2 }
    ),

    // Persist to database in batches
    Stream.grouped(20),
    Stream.mapEffect((batch) => db.upsertMedia(batch)),

    // Emit progress events for the UI
    Stream.mapAccum(0, (count, batch) => {
      const newCount = count + batch.length
      return [newCount, ScanEvent.Progress({ processed: newCount })]
    })
  )
```

### 4. Session Management & Concurrent State

Tracking who's watching what, managing transcode session lifecycles, handling pause/seek/resume — this is **concurrent state management**, and Effect's `Ref`, `Queue`, `PubSub`, and fiber model are ideal:

```typescript
const TranscodeSessionManager = Effect.gen(function* () {
  const sessions = yield* Ref.make(HashMap.empty<string, TranscodeSession>())
  const events = yield* PubSub.bounded<SessionEvent>(256)

  const getOrCreate = (
    mediaId: string,
    profile: TranscodeProfile
  ): Effect.Effect<TranscodeSession, TranscodeError> =>
    Effect.gen(function* () {
      const existing = yield* Ref.get(sessions).pipe(
        Effect.map(HashMap.get(sessionKey(mediaId, profile)))
      )

      if (Option.isSome(existing)) {
        // Bump the reference count so it doesn't get garbage collected
        yield* existing.value.addClient()
        return existing.value
      }

      // Spin up a new transcode — this calls into Rust
      const session = yield* startTranscode(mediaId, profile)

      yield* Ref.update(sessions, HashMap.set(session.key, session))
      yield* PubSub.publish(events, SessionEvent.Started({ session }))

      // When all clients disconnect, clean up after a grace period
      yield* session.onZeroClients.pipe(
        Effect.delay(Duration.seconds(30)),
        Effect.flatMap(() => stopSession(session)),
        Effect.fork
      )

      return session
    })

  return { getOrCreate, events }
})
```

---

## Where You Hit Real Walls With Pure TypeScript

### 1. Transcoding — This Is Non-Negotiable

Video transcoding is **the** performance-critical path. Let's be concrete about why:

| Operation | Node.js/TS | Rust | Difference |
|---|---|---|---|
| H.264 decode (software) | Not feasible | Via FFmpeg bindings, ~real-time | ∞ |
| VAAPI/NVENC hardware accel | Can shell out to FFmpeg | Direct API access, zero-copy | Latency, control |
| HDR→SDR tone mapping | Way too slow in JS | Real-time with GPU compute | Orders of magnitude |
| Audio resampling | Possible but slow | SIMD-optimized, real-time | 10-50x |
| Thumbnail sprite generation | ImageMagick shell-outs | Native image processing | 5-20x |

Jellyfin itself **already shells out to FFmpeg** for transcoding. The question is whether you can do better than that.

**A Rust core lets you:**

```rust
// Direct hardware acceleration without spawning FFmpeg processes
pub struct TranscodeSession {
    decoder: HardwareDecoder,    // VAAPI, CUDA, VideoToolbox
    encoder: HardwareEncoder,
    filter_graph: FilterGraph,   // tone mapping, scaling, subtitles
    segment_writer: HlsSegmentWriter,
}

impl TranscodeSession {
    /// Zero-copy pipeline: decode → filter → encode → segment
    /// All on GPU when possible
    pub fn process_packet(&mut self, packet: &Packet) -> Result<Option<Segment>> {
        let decoded = self.decoder.decode(packet)?;
        let filtered = self.filter_graph.apply(decoded)?;
        let encoded = self.encoder.encode(filtered)?;
        self.segment_writer.write(encoded)
    }
}
```

The advantage over shelling out to FFmpeg:
- **Segment-level control** — you can seek to exact keyframes, cancel mid-transcode, adjust quality on the fly
- **Shared GPU context** — multiple streams can share a single hardware encoder session
- **Zero-copy memory** — frames stay on the GPU through the entire pipeline
- **Subtitle burn-in** — render ASS/SSA subtitles in the GPU filter graph instead of a separate pass

### 2. Media Analysis

Intro/credits detection, audio fingerprinting (like Chromaprint), and scene detection are CPU-intensive DSP tasks:

```rust
// Audio fingerprinting for intro detection
// This processes millions of samples — JS would choke
pub fn detect_intro(
    episodes: &[AudioFingerprint],
    min_duration: Duration,
) -> Vec<IntroTimestamp> {
    // Cross-correlate fingerprints between episodes
    // Heavy SIMD math — perfect for Rust
    episodes.windows(2)
        .filter_map(|pair| find_common_sequence(&pair[0], &pair[1], min_duration))
        .collect()
}
```

### 3. High-Performance File I/O

Serving direct-play files to many concurrent clients benefits from `io_uring` (Linux) or `kqueue` (macOS) with zero-copy `sendfile`:

```rust
// Rust can use io_uring for true zero-copy file serving
// The file data never touches userspace memory
async fn serve_segment(path: &Path, range: ByteRange) -> io::Result<Response> {
    let file = io_uring_open(path).await?;
    let body = zero_copy_stream(file, range.start, range.length);
    Ok(Response::new(body))
}
```

Node.js's `fs.createReadStream` is decent but can't match this for high-concurrency scenarios (100+ simultaneous streams).

---

## The Integration Boundary

The cleanest architecture uses **NAPI-RS** (Rust ↔ Node.js FFI) or a **sidecar process** with IPC:

### Option A: NAPI-RS (In-Process, Lower Latency)

```typescript
// TypeScript side — calling Rust directly
import { transcode, probe, fingerprint } from "@your-server/media-core"

const TranscodeService = Layer.succeed(
  TranscodeService,
  {
    start: (input: string, profile: TranscodeProfile) =>
      Effect.tryPromise({
        try: () => transcode.startSession({
          input,
          videoCodec: profile.videoCodec,
          hwAccel: profile.hwAccel,
          outputDir: `/cache/transcode/${sessionId}`,
        }),
        catch: (e) => new TranscodeError({ reason: String(e) }),
      }),

    probe: (path: string) =>
      Effect.tryPromise({
        try: () => probe.analyze(path),
        catch: (e) => new ProbeError({ path, reason: String(e) }),
      }),
  }
)
```

```rust
// Rust side — exposed via NAPI-RS
#[napi]
pub async fn start_session(options: TranscodeOptions) -> Result<SessionHandle> {
    let decoder = HardwareDecoder::new(&options)?;
    let encoder = HardwareEncoder::new(&options)?;
    // ... spawn the transcode pipeline on a Rust async runtime
}
```

### Option B: Sidecar Process (Isolated, More Resilient)

```typescript
// The Rust transcoder runs as a separate process
// Effect manages it as a scoped resource
const RustTranscoder = Layer.scoped(
  TranscodeService,
  Effect.gen(function* () {
    const process = yield* Effect.acquireRelease(
      Effect.sync(() =>
        spawn("./media-core", ["--socket", "/tmp/media-core.sock"])
      ),
      (proc) => Effect.sync(() => proc.kill("SIGTERM"))
    )

    const rpc = yield* connectUnixSocket("/tmp/media-core.sock")

    return {
      start: (input, profile) =>
        rpc.call("transcode.start", { input, ...profile }),
      probe: (path) =>
        rpc.call("probe.analyze", { path }),
    }
  })
)
```

**Option B is what I'd actually recommend** — a transcoder crash doesn't take down your API server.

---

## Realistic Architecture Diagram

```
Clients (Web, Mobile, TV apps)
    │
    ▼
┌──────────────────────────────────────────────┐
│          Effect-TS Application Server          │
│                                                │
│  @effect/platform HTTP server                  │
│  ┌──────────┐ ┌───────────┐ ┌──────────────┐ │
│  │ Auth &   │ │ Library   │ │ Stream       │ │
│  │ Users    │ │ Manager   │ │ Negotiation  │ │
│  └──────────┘ └───────────┘ └──────┬───────┘ │
│  ┌──────────┐ ┌───────────┐        │         │
│  │ Metadata │ │ Session   │        │         │
│  │ Service  │ │ Manager   │        │         │
│  └──────────┘ └───────────┘        │         │
│       │                            │         │
│       │  TMDb/TVDB APIs            │         │
│       ▼                            ▼         │
│  ┌──────────┐              ┌──────────────┐  │
│  │ Postgres │              │ HLS Manifest │  │
│  │ (Drizzle │              │ & Segment    │  │
│  │  + Effect│              │ Serving      │  │
│  │  SQL)    │              └──────┬───────┘  │
│  └──────────┘                     │          │
│                                   │          │
├───────────────────────────────────┼──────────┤
│           Unix Socket / NAPI      │          │
├───────────────────────────────────┼──────────┤
│                                   ▼          │
│  ┌────────────────────────────────────────┐  │
│  │        Rust Media Core (sidecar)       │  │
│  │                                        │  │
│  │  • FFmpeg libav* bindings              │  │
│  │  • Hardware accel (VAAPI/NVENC/QSV)    │  │
│  │  • HLS segment writer                  │  │
│  │  • Thumbnail generation                │  │
│  │  • Audio fingerprinting                │  │
│  │  • Subtitle rendering (libass)         │  │
│  │  • Zero-copy file serving              │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

---

## The Honest Breakdown

| Aspect | Pure Effect-TS | Effect-TS + Rust |
|---|---|---|
| **Development speed** | Faster initially | Slower to set up, faster long-term |
| **Transcoding quality** | Shell out to FFmpeg CLI (like Jellyfin does) | Direct hardware API access, more control |
| **Concurrent streams** | ~10-20 transcodes (FFmpeg process per stream) | ~50+ (shared GPU contexts, less overhead) |
| **Memory usage** | Higher (Node.js + FFmpeg processes) | Lower (Rust sidecar is lean) |
| **Reliability** | FFmpeg process crashes are opaque | Structured error handling across the boundary |
| **Subtitle burn-in** | FFmpeg handles it (slow for complex ASS) | GPU-accelerated rendering |
| **Intro detection** | Would need to shell out to a tool | Native, integrated, fast |

## My Actual Recommendation

**Start with Effect-TS for everything + shell out to FFmpeg** (just like Jellyfin does). This gets you a working product fastest. The Effect-TS orchestration layer is where you'll differentiate — better stream negotiation, more reliable session management, cleaner plugin architecture.

**Then incrementally replace FFmpeg shell-outs with the Rust sidecar** as you hit specific pain points:
1. First target: **media probing** (FFprobe is slow to spawn per-file during library scans)
2. Second: **thumbnail/preview generation** (massive speedup with native image processing)
3. Third: **transcode pipeline** (the big win, but the most work)
4. Fourth: **intro detection** (nice-to-have, needs audio fingerprinting)

This way you're never blocked — you have a working system at every stage, and the Rust boundary is driven by measured needs rather than premature optimization.
