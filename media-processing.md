# Using Effect-TS Streams in Media Processing Workflows

This is a rich topic. The core idea is that Effect-TS doesn't *replace* media APIs — it **wraps and orchestrates** them, giving you typed errors, resource safety, composability, and backpressure that the raw Web/Node APIs lack.

Let me walk through several practical patterns.

---

## 1. Capturing Media as an Effect Stream

The browser's `MediaRecorder` API is event-driven and messy. Effect's `Stream.async` lets you bridge it into a clean, composable stream:

```typescript
import { Stream, Effect, Chunk, Scope } from "effect"

const captureAudio = (
  constraints: MediaStreamConstraints = { audio: true }
): Stream.Stream<Uint8Array, Error> =>
  Stream.unwrapScoped(
    Effect.gen(function* () {
      // Acquire the media stream with resource safety
      const mediaStream = yield* Effect.acquireRelease(
        Effect.tryPromise({
          try: () => navigator.mediaDevices.getUserMedia(constraints),
          catch: (e) => new Error(`Failed to get user media: ${e}`),
        }),
        (stream) =>
          Effect.sync(() => {
            stream.getTracks().forEach((track) => track.stop())
          })
      )

      const recorder = new MediaRecorder(mediaStream, {
        mimeType: "audio/webm;codecs=opus",
      })

      // Bridge the event-driven API into a pull-based Effect Stream
      const chunks = Stream.async<Uint8Array, Error>((emit) => {
        recorder.ondataavailable = (event) => {
          if (event.data.size > 0) {
            event.data
              .arrayBuffer()
              .then((buf) =>
                emit(Effect.succeed(Chunk.of(new Uint8Array(buf))))
              )
          }
        }

        recorder.onerror = () => {
          emit(Effect.fail(new Error("MediaRecorder error")))
        }

        recorder.onstop = () => {
          emit(Effect.fail(undefined as never)) // signal end
        }

        recorder.start(250) // emit a chunk every 250ms
      })

      return chunks
    })
  )
```

**What this buys you:**
- The microphone track is **automatically stopped** when the stream's scope closes — no leaked hardware access.
- Errors are **typed and propagated** through the stream.
- Downstream consumers can apply backpressure naturally.

---

## 2. Processing Pipelines with Composable Stages

Once you have media data as a `Stream<Uint8Array>`, you can build multi-stage pipelines using standard combinators:

```typescript
import { Stream, Schedule, Duration } from "effect"

// A pipeline that captures audio, batches it, processes it,
// and sends it to a server
const pipeline = captureAudio({ audio: true }).pipe(
  // --- Stage 1: Normalize chunk sizes ---
  Stream.rechunk(16384), // 16KB chunks

  // --- Stage 2: Add metadata ---
  Stream.mapAccum(0, (sequenceNum, audioChunk) => [
    sequenceNum + 1,
    {
      seq: sequenceNum,
      timestamp: Date.now(),
      data: audioChunk,
    },
  ]),

  // --- Stage 3: Batch for network efficiency ---
  Stream.grouped(4), // group 4 chunks at a time

  // --- Stage 4: Send to server with retry ---
  Stream.mapEffect(
    (batch) =>
      Effect.tryPromise({
        try: () =>
          fetch("/api/audio/upload", {
            method: "POST",
            body: JSON.stringify(batch),
          }),
        catch: (e) => new Error(`Upload failed: ${e}`),
      }).pipe(
        Effect.retry(Schedule.exponential(Duration.millis(200)).pipe(
          Schedule.compose(Schedule.recurs(3))
        ))
      ),
    { concurrency: 2 } // allow 2 in-flight uploads
  )
)
```

This is where Effect streams really shine compared to hand-rolling `addEventListener` chains — each stage is **independently testable, reorderable, and typed**.

---

## 3. Real-Time Transcription / AI Pipeline

A very common modern pattern: stream audio to a speech-to-text service and process the results.

```typescript
import { Stream, Effect, Queue } from "effect"

// Tagged error types for precise handling
class TranscriptionError {
  readonly _tag = "TranscriptionError"
  constructor(readonly message: string) {}
}

class ConnectionError {
  readonly _tag = "ConnectionError"
  constructor(readonly message: string) {}
}

const realtimeTranscription = (
  audioStream: Stream.Stream<Uint8Array, Error>
): Stream.Stream<string, TranscriptionError | ConnectionError> =>
  Stream.unwrapScoped(
    Effect.gen(function* () {
      // Manage the WebSocket as a scoped resource
      const ws = yield* Effect.acquireRelease(
        Effect.try({
          try: () => new WebSocket("wss://api.transcription.service/v1/stream"),
          catch: () => new ConnectionError("Failed to create WebSocket"),
        }),
        (ws) => Effect.sync(() => ws.close())
      )

      // Wait for connection to open
      yield* Effect.async<void, ConnectionError>((resume) => {
        ws.onopen = () => resume(Effect.succeed(undefined))
        ws.onerror = () =>
          resume(Effect.fail(new ConnectionError("WebSocket failed to open")))
      })

      // Fork a fiber that sends audio chunks into the WebSocket
      yield* audioStream.pipe(
        Stream.mapEffect((chunk) =>
          Effect.sync(() => ws.send(chunk))
        ),
        Stream.runDrain,
        Effect.fork // run in background fiber
      )

      // The output stream: transcription results coming back
      return Stream.async<string, TranscriptionError>((emit) => {
        ws.onmessage = (event) => {
          try {
            const result = JSON.parse(event.data as string)
            if (result.text) {
              emit(Effect.succeed(Chunk.of(result.text as string)))
            }
          } catch {
            emit(
              Effect.fail(new TranscriptionError("Invalid response format"))
            )
          }
        }

        ws.onerror = () => {
          emit(Effect.fail(new TranscriptionError("WebSocket error")))
        }
      })
    })
  )

// Usage: compose it naturally
const fullPipeline = captureAudio({ audio: true }).pipe(
  (audio) => realtimeTranscription(audio),
  Stream.scan("", (transcript, newText) => transcript + " " + newText),
  Stream.debounce(Duration.millis(300)),
  Stream.tap((current) =>
    Effect.sync(() => updateUI(current))
  )
)
```

---

## 4. Video Frame Processing (e.g., with Canvas)

You can model individual video frames as stream elements:

```typescript
const captureVideoFrames = (
  video: HTMLVideoElement,
  fps: number = 30
): Stream.Stream<ImageData, Error> =>
  Stream.unwrapScoped(
    Effect.gen(function* () {
      const canvas = document.createElement("canvas")
      canvas.width = video.videoWidth
      canvas.height = video.videoHeight
      const ctx = canvas.getContext("2d")!

      return Stream.fromSchedule(
        Schedule.spaced(Duration.millis(1000 / fps))
      ).pipe(
        Stream.map(() => {
          ctx.drawImage(video, 0, 0)
          return ctx.getImageData(0, 0, canvas.width, canvas.height)
        }),
        // Stop when the video ends
        Stream.takeUntilEffect(
          Effect.sync(() => video.ended)
        )
      )
    })
  )

// Example: detect objects in frames with concurrency control
const objectDetection = captureVideoFrames(videoElement, 10).pipe(
  // Only process every 3rd frame to save CPU
  Stream.zipWithIndex,
  Stream.filter(([_, idx]) => idx % 3 === 0),
  Stream.map(([frame, _]) => frame),

  // Run inference with bounded concurrency
  Stream.mapEffect(
    (frame) =>
      Effect.tryPromise({
        try: () => mlModel.detect(frame),
        catch: (e) => new Error(`Detection failed: ${e}`),
      }),
    { concurrency: 2 }
  ),

  // Overlay results on UI
  Stream.tap((detections) =>
    Effect.sync(() => drawBoundingBoxes(detections))
  )
)
```

---

## 5. Server-Side: FFmpeg Orchestration with Node.js

On the backend, you can wrap `child_process` spawns of FFmpeg as Effect streams:

```typescript
import { Stream, Effect, Chunk } from "effect"
import { spawn } from "child_process"

const transcodeToMp4 = (
  inputPath: string
): Stream.Stream<Uint8Array, Error> =>
  Stream.unwrapScoped(
    Effect.gen(function* () {
      const proc = yield* Effect.acquireRelease(
        Effect.sync(() =>
          spawn("ffmpeg", [
            "-i", inputPath,
            "-c:v", "libx264",
            "-movflags", "frag_keyframe+empty_moov", // streamable MP4
            "-f", "mp4",
            "pipe:1", // output to stdout
          ])
        ),
        (proc) =>
          Effect.sync(() => {
            if (!proc.killed) proc.kill("SIGTERM")
          })
      )

      return Stream.async<Uint8Array, Error>((emit) => {
        proc.stdout!.on("data", (chunk: Buffer) => {
          emit(Effect.succeed(Chunk.of(new Uint8Array(chunk))))
        })

        proc.stderr!.on("data", (data: Buffer) => {
          // FFmpeg logs to stderr — you could parse progress here
        })

        proc.on("close", (code) => {
          if (code !== 0) {
            emit(Effect.fail(new Error(`FFmpeg exited with code ${code}`)))
          } else {
            emit(Effect.fail(undefined as never)) // signal end
          }
        })
      })
    })
  )

// Compose: transcode and upload to S3 in chunks
const transcodeAndUpload = transcodeToMp4("/input/video.mov").pipe(
  Stream.rechunk(1024 * 1024), // 1MB chunks
  Stream.mapEffect((chunk) => uploadPartToS3(chunk)),
  Stream.runDrain
)
```

---

## Key Patterns Summary

| Pattern | What Effect Gives You |
|---|---|
| **`Stream.async`** | Bridge event-driven media APIs into composable streams |
| **`acquireRelease`** | Guarantee cleanup of hardware (mic, camera), sockets, child processes |
| **`mapEffect` with concurrency** | Bounded parallelism for CPU/GPU-heavy processing |
| **`rechunk` / `grouped`** | Control chunk sizes for network or codec alignment |
| **Typed errors** | Distinguish `ConnectionError` from `TranscriptionError` at the type level |
| **`Stream.debounce` / `Stream.throttle`** | Rate-limit for real-time UI updates |
| **Fiber forking** | Run send and receive sides of a WebSocket independently |

---

## When This Approach Works Well

✅ **Orchestration-heavy** workflows (capture → process → upload → notify)
✅ Scenarios where **resource leaks** are dangerous (hardware access, child processes)
✅ Pipelines that need **retry, timeout, and error recovery** semantics
✅ When you want **testability** — each pipeline stage is a pure function on streams

## When You Might Not Need It

⚠️ Simple one-shot `MediaRecorder` → `Blob` → upload
⚠️ Latency-critical paths where the abstraction overhead matters (sub-millisecond audio DSP)
⚠️ When you're already deep in a framework like GStreamer or WebCodecs that has its own pipeline model

The sweet spot is **application-level media orchestration** — not low-level DSP, but the glue that connects capture, processing, networking, and error handling into a reliable system.
