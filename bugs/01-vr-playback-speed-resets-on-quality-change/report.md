# [VR player] Changing quality resets the playback speed to 1x, but Settings → Playback still shows the old speed

| Field | Value |
| --- | --- |
| **Component** | DeoVR web player, VR mode (WebXR), Settings → Playback, quality menu |
| **Type** | Functional; UI shows a state that does not match the playback |
| **Severity** | Major: a playback setting is lost without notice, and the UI hides that |
| **Priority** | Medium |
| **Reproducibility** | _[e.g. 5/5]_ |
| **Video** | [▶ Watch](01-vr-playback-speed-resets-on-quality-change.mp4) · [⬇ Download, 9.8 MB](https://github.com/SUPEZ/q3-test-releases/raw/main/bugs/01-vr-playback-speed-resets-on-quality-change/01-vr-playback-speed-resets-on-quality-change.mp4) (50 s, MP4 H.264 + AAC, with sound) |

## Environment

- Device: Meta Quest 3
- Browser: Meta Quest Browser _[version]_
- Headset OS: Horizon OS _[version]_
- Site: https://deovr.com/
- Video used: _[link]_
- Date found: 2026-12-12

## Preconditions

- A video is open on deovr.com.
- The video is playing in VR mode (WebXR session started from the site).

## Steps to reproduce

1. In the VR player, open **Settings** on the control bar.
2. Go to **Playback** and set a speed other than 1x, for example **1.5x**.
3. Make sure the video now plays faster.
4. Open the quality menu and select another quality, for example **2880p → 2160p**.
5. Watch the video for a few seconds, then open **Settings → Playback** again.

## Actual result

- After the quality change, the video plays at normal speed (1x).
- **Settings → Playback** still shows the speed set in step 2 (1.5x).
- The menu and the real playback speed disagree.

## Expected result

- The video keeps playing at the chosen speed (1.5x) after the quality change, and the menu shows 1.5x.
- If the speed is reset on purpose, the menu shows 1x.
- In both cases the menu matches the real playback speed.

## Additional information

- Possible cause: the quality change loads a new video source. A new source starts with `playbackRate = 1`, and the speed kept by the player is not applied to it again.

## Why I chose this bug

- **Core feature affected.** Speed and quality are basic playback settings, and users often change quality after the speed, for example when the network is slow. Playback quietly breaks a choice the user made.
- **The UI says the opposite of what happens.** The user cannot tell what went wrong and may decide the speed setting does not work at all. A silent mismatch like this is worse than a visible error.
