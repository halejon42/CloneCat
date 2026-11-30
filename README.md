# CloneCat

Film yourself on your phone and watch a character copy your body and face.

Live prototype: https://halejon42.github.io/CloneCat/ (basics only: `/basics.html`)

## How it works

- **Capture:** live camera (`getUserMedia` + `MediaRecorder`, front or back, up to 15 s) or any video file.
- **Body:** MediaPipe Pose Landmarker (full model), run frame by frame at 30 Hz, then smoothed with a zero-lag Gaussian.
- **Face:** each frame, a zoomed square crop around the head goes to MediaPipe Face Landmarker. Blendshapes drive blinks, mouth, smile and brows. Landmarks drive head turn.
- **Characters:** four 2D cartoons drawn on canvas (Mochi the cat, Bolt the robot, Pickle the dinosaur, Boo the ghost) and three lifelike 3D figures in three.js (a wooden mannequin, marble, terracotta), driven by the pose world landmarks.
- **Output:** the stage or a "You as…" collage of every character is recorded with `MediaRecorder` and saved or shared.

Everything runs on the phone. No video leaves the device.

## Files

- `index.html`: CloneCat Studio (body + face, cartoon + lifelike, live camera, collage).
- `basics.html`: the first prototype (body only, cartoons).
- `mp/`: MediaPipe tasks-vision 0.10.14 bundle and wasm, three.js r128, and the pose and face models (base64-encoded `.task` files).

## Licences

MediaPipe (tasks-vision and models) and three.js are Apache-2.0 and MIT respectively. All characters are original.
