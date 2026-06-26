# Gesture Puzzle: Studio Edition Premium

A browser-based gesture puzzle game that uses **MediaPipe Hands** to capture a photo from your webcam and turn it into a **3×3 jigsaw**. You then **pinch & drag** pieces into the correct grid positions.

---

## Demo / How to Run

1. Open `index.html` in a modern browser (Chrome/Edge recommended).
2. Allow webcam access when prompted.
3. **Capture**:
   - Hold **both hands** so the game can form a “frame” around your photo region.
   - When the capture timer completes (~1 second), the photo is sliced into pieces.
4. **Solve**:
   - **Pinch** (thumb + index close together) to pick up and drag a piece.
   - Release pinch to snap the piece into the nearest grid cell.
5. Use **↺ Reset** to start over.

---

## Controls (Gesture Mapping)

- **Hold Frame (Capture mode)**: Requires **2 hands**.
- **Pick/Drag Pieces (Puzzle mode)**: Use **pinch detection** on the **first detected hand**:
  - Pinch is detected via distance between landmarks **thumb (4)** and **index tip (8)**.

---

## Gameplay Mechanics

- The puzzle board is a **3×3 grid**.
- Each piece uses a stylized **jigsaw path** (bezier tabs/slots) for masking and outlining.
- Pieces are **placed randomly** outside the main grid area at capture time.
- Snapping occurs when a released piece is within a threshold distance of a grid cell.
- Win condition: all **9 pieces** are at their correct row/column.

---

## Tech Stack

- **Single-file HTML** app (`index.html`)
- **Canvas** rendering for the capture frame, jigsaw pieces, and UI
- **Web Audio API** for short tones
- **MediaPipe Hands** (loaded via CDN):
  - `@mediapipe/hands`
  - `@mediapipe/camera_utils`

---

## Notes / Requirements

- Requires a webcam and permissions.
- Performance depends on device/browser support for WebGL and MediaPipe.
- Audio uses the browser’s Web Audio context; some browsers may require user interaction to enable sound.

---

## File Overview

- `index.html`: All UI, game logic, MediaPipe integration, and rendering live in this file.

---

Enjoy the puzzle!
