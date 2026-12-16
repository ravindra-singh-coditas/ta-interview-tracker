# ADR 0005: Compress photos to 320 px JPEG and store them as data URLs

Status: Proposed · Date: 2026-12-16 · Deciders: tech lead

## Context

Security can attach a photo of each interviewer (FR-3.3). All data lives in localStorage (ADR 0002), which holds about 5 MB per site. A phone photo is 2–5 MB, and as a base64 data URL about a third bigger. One raw photo could fill the storage. NFR-4 asks for photos to be shrunk before saving.

## Options considered

1. **Store the original image.** Simple; fills storage after one or two photos.
2. **Resize to 320 px longest side, JPEG quality 0.8, as a data URL in the same store.** About 15–40 KB each; fits easily; one storage system.
3. **Store photos in IndexedDB as Blobs**, and keep only an ID in localStorage. Much more space, but a second storage system and a harder sync between tabs.

## Decision

Option 2. A pure function, `compressImage(source)`, draws the image onto a canvas at 320 px on the longest side and exports `image/jpeg` at quality 0.8. Re-encoding also strips EXIF metadata, including any GPS location (see best-practices/security.md). See spec 05.

## Consequences

+ 5 photos take about 150 KB, well inside the limit, with room for many more.
+ One store, so photos sync between tabs like everything else.
+ Uploaded files are cleaned by re-encoding.
- 320 px is a thumbnail. Fine for recognising someone at the front desk, but not for printing a badge.
- Storage can still fill up in an extreme case. Handled by the "storage full" toast (AC-02.8).

## Revisit when

Photos need to be bigger (badge printing), or more than about 100 photos need keeping. Then move to IndexedDB (option 3) or a backend.
