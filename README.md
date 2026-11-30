# CloneCat

Film yourself on your phone and watch a character copy your body and face.

Live prototype: https://halejon42.github.io/CloneCat/ (basics only: `/basics.html`)

## How it works

- **Capture:** hands-free. Tap Go, and the live pose tracker waits until your whole body (or your face, in close-up mode) is in frame for a second, counts down out loud, records 10 s and beeps. Or use any video file.
- **Body:** MediaPipe Pose Landmarker (full model), run frame by frame at 30 Hz, then smoothed with a zero-lag Gaussian.
- **Face:** each frame, a zoomed square crop around the head goes to MediaPipe Face Landmarker. Blendshapes drive blinks, mouth, smile and brows. Landmarks drive head turn.
- **Characters:** four 2D cartoons drawn on canvas (Mochi the cat, Rivet the robot, Pickle the dinosaur, Wisp the ghost) four furry 3D cats (shell-rendered fur: Marmalade, Smokey, Domino, Suki) and three 3D statues (wood mannequin, marble, terracotta), all built in code in three.js and driven by the pose world landmarks. Moving around the room carries into 3D: sideways travel from the hips' position in frame, toward/away from the body's apparent size.
- **Output:** the stage or a "You as…" collage of every character is recorded with `MediaRecorder` and saved or shared.

Everything runs on the phone. No video leaves the device.

## Files

- `index.html`: CloneCat Studio (body + face, cartoon + lifelike, live camera, collage).
- `basics.html`: the first prototype (body only, cartoons).
- `mp/`: MediaPipe tasks-vision 0.10.14 bundle and wasm, three.js r128, and the pose and face models (base64-encoded `.task` files).

## Licences

MediaPipe (tasks-vision and models) and three.js are Apache-2.0 and MIT respectively. All characters are original.
