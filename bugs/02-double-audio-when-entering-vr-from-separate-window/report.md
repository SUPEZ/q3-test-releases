# [VR entry] While VR loads, the paused window video can be played again, and both videos play their audio

| Field | Value |
| --- | --- |
| **Component** | DeoVR web player: the video in a separate window and entering VR mode (WebXR) |
| **Type** | Functional: playback state is not locked while VR is loading |
| **Severity** | Major: two audio tracks play at once, and the window video keeps running hidden while the user is in VR |
| **Priority** | Medium |
| **Reproducibility** | _[e.g. 5/5]_ |
| **Video** | [▶ Watch](02-double-audio-when-entering-vr-from-separate-window.mp4) · [⬇ Download, 9.4 MB](https://github.com/SUPEZ/q3-test-releases/raw/main/bugs/02-double-audio-when-entering-vr-from-separate-window/02-double-audio-when-entering-vr-from-separate-window.mp4) (50 s, MP4 H.264 + AAC, with sound) |

## Environment

- Device: Meta Quest 3
- Browser: Meta Quest Browser _[version]_
- Headset OS: Horizon OS _[version]_
- Site: https://deovr.com/
- Video used: _[link]_
- Date found: 2026-12-12

## Steps to reproduce

1. On deovr.com, open a video in a separate window.
2. Start the video in that window.
3. Press the button that plays the video in VR.
4. While the VR (XR) scene is still loading, press **Play** on the video in the window again.
5. Wait for the VR player to open.

## Actual result

- At step 3 the window video pauses.
- While VR is loading, the paused window video can be started again.
- After the VR player opens, the window video keeps playing.
- Audio comes from two sources at once: the window video and the VR video.

## Expected result

- From pressing the VR button until the VR player opens, the window video cannot be started: its controls are disabled or covered by the loading state.
- If the window video was started anyway, it is paused (or muted) when the VR session begins.
- Only the VR video is heard.

## Additional information

- The gap is between pausing the window video (step 3) and the start of the VR session. Playback controls stay active during this gap.

## Why I chose this bug

- **It breaks the main flow.** Entering VR is the core feature of DeoVR, and two audio tracks at once are noticed right away and spoil the experience.
- **It costs resources.** On a standalone headset, a second hidden video keeps decoding in the background and wastes performance and battery while the user is in VR.
