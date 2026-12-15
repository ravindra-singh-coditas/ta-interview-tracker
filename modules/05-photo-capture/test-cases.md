# Test cases: Module 05, Photo capture

Status: Draft
Camera tests can't be fully automated. Playwright's fake media device (`--use-fake-device-for-media-stream`) covers the happy path; the rest are manual checks on real devices before the demo.

| ID | Scenario | Steps | Expected | Type |
|---|---|---|---|---|
| TC-05.1 | Open modal | Click Photo on int-2 | Modal "Photo: Marcus Daniel"; Camera tab active | Unit |
| TC-05.2 | Capture (fake camera) | Allow camera, click Capture, then Use photo | Avatar shows the image; toast "Photo saved for Marcus Daniel" | E2E |
| TC-05.3 | Retake | Capture, then Retake | Live preview again; nothing saved | E2E |
| TC-05.4 | Permission denied | Mock `getUserMedia` to reject with `NotAllowedError` | Message about blocked access; Upload tab active | Unit |
| TC-05.5 | No camera API | `navigator.mediaDevices` undefined | "No camera available…"; Upload tab active | Unit |
| TC-05.6 | Stream stopped | Open camera, close the modal (×, Esc, overlay, Use photo) | `track.stop()` called each time | Unit (4 cases) |
| TC-05.7 | Upload valid image | Choose a 3000×2000 JPEG | Preview shown; after save the stored image is 320×213 | Unit |
| TC-05.8 | Upload non-image | Choose `notes.pdf` | "Please choose an image file"; nothing saved | Unit |
| TC-05.9 | Upload too large | Choose a 12 MB image | "Image is too large (max 10 MB)" | Unit |
| TC-05.10 | Compression size | `compressImage` on a 4000×3000 PNG | JPEG data URL; longest side 320; under 60 KB | Unit |
| TC-05.11 | Portrait image | 1000×2000 | Saved as 160×320 | Unit |
| TC-05.12 | Remove photo | int-1 has a photo, click Remove photo | Avatar shows initials again | Unit |
| TC-05.13 | Exited | int-1 Exited | Photo button disabled | Unit |
| TC-05.14 | Persists and syncs | Save a photo, reload; also check the second tab | Photo still there in both | E2E |
| TC-05.15 | Real devices | Chrome desktop, Safari iOS, Chrome Android | Camera opens, capture works, light turns off on close | Manual |
