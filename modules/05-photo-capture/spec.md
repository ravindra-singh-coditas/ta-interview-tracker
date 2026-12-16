# Module 05: Photo capture

Status: Draft
Depends on: 02, 03, 04
Covers: FR-3.3, NFR-4, Q6

## Purpose

Security can attach a photo of the interviewer, taken with the device camera or uploaded from a file. No face recognition (out of scope).

## Flow

The **Photo** / **Retake** button on a Security row opens the **Photo modal** for that interviewer.

Modal title: "Photo: {Interviewer name}". It has two tabs:

### Tab 1: Camera (default when `navigator.mediaDevices.getUserMedia` exists)
1. Ask for the camera with `getUserMedia({ video: { facingMode: 'user' } })`.
2. Show a live `<video>` preview (mirrored), with a **Capture** button.
3. Capture draws the frame to a canvas and shows the still image, with **Retake** and **Use photo**.
4. Errors:
   - Permission denied → "Camera access was blocked. Allow it in your browser, or use Upload instead." Switch to the Upload tab.
   - No camera, or not a secure context (http that isn't localhost) → "No camera available. Use Upload instead." Switch to the Upload tab.
5. The camera stream is **always stopped** (`track.stop()`) when the modal closes, whatever the reason.

### Tab 2: Upload
1. A drop zone plus a file input: `accept="image/*"`, with `capture="user"` so phones offer the camera directly.
2. Accept JPEG, PNG, WebP, HEIC (if the browser can decode it). Reject anything that isn't an image with "Please choose an image file".
3. Reject files over 10 MB before reading them: "Image is too large (max 10 MB)".
4. Show a preview, then **Use photo**.

### Saving
- **Use photo** compresses the image: longest side at most **320 px**, JPEG at quality **0.8**, giving roughly 15–40 KB. Then it calls `setPhoto(id, dataUrl)`.
- Toast: "Photo saved for Priya Sharma".
- The avatar in the Security and TA tables shows the photo from then on.
- If the interviewer already has a photo, the modal shows it with **Remove photo**, which calls `setPhoto(id, null)`.
- If saving fails because storage is full, module 02 shows its toast and the modal stays open.

## Rules

- Photo is optional and doesn't block Check In (Q6).
- Photos can't be added or changed once the status is Exited.
- Compression is a pure function, `compressImage(file | canvas) → Promise<string>`, so it can be unit tested.

## Acceptance criteria

- AC-05.1 Camera capture works on localhost or https with permission granted.
- AC-05.2 When the camera is blocked or missing, the modal falls back to Upload without a dead end.
- AC-05.3 Uploaded and captured images are saved at 320 px or less and under 60 KB.
- AC-05.4 The camera light turns off when the modal closes.
- AC-05.5 The photo shows in both dashboards, survives a reload, and syncs to other tabs.
- AC-05.6 A photo can be removed, and photos can't be added or changed once the status is Exited.
