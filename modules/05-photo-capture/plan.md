# Plan: Module 05, Photo capture

Status: Draft
Inputs: [spec.md](spec.md), [test-cases.md](test-cases.md), [design.html](design.html)
Phase: P4 (see the [overall plan](../../plan.md)). Can be built at the same time as module 07.

## Goal

Attach a small, compressed photo to an interviewer, from the camera or from a file, with a fallback that always works.

## Build order

1. **Compression first.** `compressImage(source: File | HTMLCanvasElement): Promise<string>`. Load the file with `createImageBitmap` (falling back to `<img>`), scale the longest side to 320 px, and return `canvas.toDataURL('image/jpeg', 0.8)`. It's pure and unit tested.
2. **Upload tab.** File input + drop zone. Check the type and size **before** reading the file. Show a preview, then **Use photo**.
3. **Camera tab.** A `useCamera()` hook that wraps `getUserMedia`, exposes `stream`, `error` and `stop()`, and calls `stop()` in its cleanup. Capture draws the `<video>` frame to a canvas, then calls `compressImage(canvas)`.
4. **Fallback.** Map `NotAllowedError` to the "blocked" message, and a missing API or insecure context to "no camera". Both switch to the Upload tab.
5. **Wire up.** Photo/Retake on `SecurityRow` opens the modal. `setPhoto` saves it. `PersonCell` shows it in both dashboards.

## Files

| File | Change |
|---|---|
| `src/features/photo/{PhotoModal,CameraTab,UploadTab}.tsx` | New |
| `src/features/photo/{compressImage,useCamera}.ts` | New |
| `src/features/security/SecurityRow.tsx` | Wire up the Photo button |
| `tests/e2e/photo.spec.ts` | New (uses the fake camera) |

## Decisions

- **320 px JPEG at 0.8** keeps each photo around 30 KB, so 5 photos take about 150 KB of the roughly 5 MB available.
- **Default to the camera** only when the API exists. Otherwise open straight on Upload.
- **Stop the stream on every close path.** The hook's cleanup does it, so no close button can miss it (TC-05.6).

## Risks

| Risk | What we do about it |
|---|---|
| iOS Safari camera quirks (`playsinline`, autoplay) | Set `playsInline muted autoPlay` on `<video>`; real-device check in T-05.5 |
| HEIC uploads don't decode in Chrome | Show the "Please choose an image file" message if decoding fails |
| Camera is blocked inside an iframe | Deploy as a top-level https page (P6) |

## Done when

- Every task in [tasks.md](tasks.md) is Done
- TC-05.1 to TC-05.14 pass; TC-05.15 checked by hand on 3 devices
