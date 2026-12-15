# Quest View – hand-tracking mixed-reality launcher (Android)

CameraX passthrough + MediaPipe HandLandmarker + hardware-accelerated Canvas spatial UI + real app launching.

## Build & install
1. Install Android Studio (Koala or newer) with Android SDK 34.
2. File > Open > this folder. Let Gradle sync (it generates the Gradle wrapper and
   downloads `hand_landmarker.task` into `app/src/main/assets/` on first build; needs internet once).
   If the download fails, fetch it manually:
   https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/latest/hand_landmarker.task
3. On the phone: enable Developer options + USB debugging, connect, press Run.
4. Grant Camera (and Notifications on Android 13+). Hold the phone in landscape, rear camera facing your hands.

## Controls
- Index finger = cursor. Thumb+index pinch = click / grab. Hold open palm 0.7 s = toggle home menu.
- Pinch a title bar to move, the bottom-right corner to resize, drag inside the app list to scroll.

## Files
- MainActivity.kt   permissions, CameraX preview + 640x480 analysis, notification return path
- HandTracker.kt    MediaPipe LIVE_STREAM wrapper (GPU, falls back to CPU)
- GestureEngine.kt  pinch / point / palm classification, 1-Euro smoothing, tunable constants
- SpatialView.kt    windows, dock, cursor, drag/resize/scroll, drawing
- AppRepository.kt  PackageManager app list + launch intents

## Tuning
Edit constants at the top of GestureEngine.kt (PINCH_ON/OFF, PALM_HOLD_MS, LOOKBACK_MS).
Set TILT = 0f in SpatialView if the 3D tilt looks odd on your device.
