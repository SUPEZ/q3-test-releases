# Test checklist: DeoVR video page

**Page:** a single video page, for example https://deovr.com/r8sw8t (a 360° 8K VR tour).

**Why this page:** it is where a visitor watches a video, in 2D in the browser or in VR in the headset. That is the core of DeoVR. Most traffic and most of the product's value pass through this page: if it breaks, the platform is broken for the user.

**Priorities:**
- **P1:** the main scenario (watch the video in 2D or in VR) does not work, or the user cannot watch at all. Must pass before a release.
- **P2:** an important feature is broken or works wrongly, but there is a workaround and the video can still be watched.
- **P3:** a secondary feature or cosmetics; it is noticeable, but watching is not affected.

| # | Check (what to verify → expected result) | Priority | Why this priority |
| --- | --- | --- | --- |
| 1 | Open the page on desktop and in Meta Quest Browser → the title, player and description load within a few seconds, with no errors in the console | P1 | Everything else depends on the page loading. A failure affects every visitor of the page and is seen right away. |
| 2 | Press Play in the 2D player → the video starts within a few seconds and plays without endless buffering; Pause stops it | P1 | Watching the video is why the user came. If playback does not start, the page has no value. |
| 3 | In Quest Browser, press the "watch in VR" button → a WebXR session starts and the video continues in VR from the same position | P1 | VR viewing is DeoVR's main difference from ordinary video sites. Entering VR involves WebXR, the browser and the headset, so it breaks more easily than 2D playback. |
| 4 | Check the projection in VR (360°/180°, mono/stereo) → the image is not distorted, doubled or stretched, and the horizon is level | P1 | A wrong projection makes the video unwatchable and can cause motion sickness. It depends on each video's metadata, so new uploads can break it. |
| 5 | Exit VR with the player's Exit button and with the headset's system button → the page returns, the 2D player is paused at the same time, and the page responds | P1 | If the user gets stuck in VR or the page freezes after exit, they have to reload and lose their place. Every VR session ends this way. |
| 6 | Only one video plays at a time: start the 2D video, enter VR, and also try to play in the page while VR loads → only the VR video is heard | P2 | Two audio tracks spoil the experience at once and waste the headset's resources. It needs a specific sequence of actions, so fewer users hit it than a P1 failure. |
| 7 | Move the seek bar to about 50 % and then to 10 % (in 2D and in VR) → the video jumps to the chosen time and plays on within a few seconds | P2 | Long VR videos are often watched with seeking. If it fails, the user can still watch from the start, so it is not P1. |
| 8 | Change the quality (for example 2880p → 2160p) after setting a speed of 1.5x → the position and the speed are kept, and the menu shows the real speed | P2 | Changing quality reloads the video source and can silently reset other settings (a known bug of this kind). Users change quality often when the network is slow. |
| 9 | Change the volume and mute, then enter VR → the sound is the same level in VR and there is no loud burst at the start | P2 | A sudden loud sound in a headset is unpleasant, since the speakers are at the ears. The video can still be watched, so it is P2. |
| 10 | As a guest, press Like / Add to playlist / Subscribe → the sign-in prompt appears; when signed in → the action is saved and shown after a reload | P2 | These actions keep users on the platform and feed recommendations, which matters for retention and revenue. They do not stop watching, so they are not P1. |
| 11 | Watch for a minute in VR on Quest 3 → the frame rate stays at the headset's refresh rate (72/90 fps) with no regular stutter | P2 | Stutter in VR is felt much more strongly than on a screen and causes discomfort. It is likely to appear on heavy 8K videos and weaker headsets. |
| 12 | Press Next / Previous video (in 2D and in VR) → another video opens, and the title and description update | P3 | It helps users keep watching, but the user can also go back to the catalogue. A failure is noticeable but does not block watching. |
| 13 | Open the page at a mobile width (375 px) → the player and controls fit, nothing overlaps, and there is no horizontal scroll | P3 | Many visitors first find a video on a phone and only then watch in a headset. A broken layout looks bad, but the main viewing happens elsewhere. |
| 14 | Switch the site language → the player's buttons and the page texts are translated, and long words do not break the layout | P3 | It affects international users and the impression of quality. It is visible but does not stop anyone from watching. |
