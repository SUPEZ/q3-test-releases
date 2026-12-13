# Q3Test

**English** · [Русский](README.ru.md)

<!-- repository-only: the release script leaves this part out of the archives -->
<p align="center">
  <a href="Content/Autotesting%20decoy%20controller.mp4"><img src="Content/autotest-preview.gif" width="100%" alt="Q3Test runs an autotest on Meta Quest 3: the virtual controller presses the buttons of the DeoVR VR player"></a>
</p>
<p align="center"><sub>An autotest run in the headset: 5 seconds from the start, the middle and the end, at normal speed. Full video, 1:53: <a href="Content/Autotesting%20decoy%20controller.mp4">▶ watch</a> · <a href="https://github.com/SUPEZ/q3-test-releases/raw/main/Content/Autotesting%20decoy%20controller.mp4">⬇ download</a></sub></p>

## What is in this repository

| Where | What it is |
| --- | --- |
| [**Releases**](../../releases/latest) | Ready builds of Q3Test for Windows and Linux. See [Quick start](#quick-start) below |
| [`bugs/`](bugs) | Two bug reports for the DeoVR VR player, each with a video of the bug |
| [`checklist/`](checklist/checklist.md) | A test checklist for a DeoVR video page: 14 checks with priorities and reasons |
| [`Content/`](Content) | A video of an autotest run in the headset and its animation at the top of this page |

**Bug reports.** Each bug has its own folder with `report.md` and a video. The report has the environment, steps, actual and expected result, and why this bug was chosen.

| Bug | Report | Video |
| --- | --- | --- |
| Changing quality resets the playback speed to 1x, but the menu still shows the old speed | [report](bugs/01-vr-playback-speed-resets-on-quality-change/report.md) | [▶ watch](bugs/01-vr-playback-speed-resets-on-quality-change/01-vr-playback-speed-resets-on-quality-change.mp4) · [⬇ download, 9.8 MB](https://github.com/SUPEZ/q3-test-releases/raw/main/bugs/01-vr-playback-speed-resets-on-quality-change/01-vr-playback-speed-resets-on-quality-change.mp4) |
| While VR loads, the paused window video can be played again, and both videos play their audio | [report](bugs/02-double-audio-when-entering-vr-from-separate-window/report.md) | [▶ watch](bugs/02-double-audio-when-entering-vr-from-separate-window/02-double-audio-when-entering-vr-from-separate-window.mp4) · [⬇ download, 9.4 MB](https://github.com/SUPEZ/q3-test-releases/raw/main/bugs/02-double-audio-when-entering-vr-from-separate-window/02-double-audio-when-entering-vr-from-separate-window.mp4) |

Each video is 50 seconds long, about 10 MB, MP4 (H.264 + AAC) with sound, so any browser or player opens it. **Watch** opens the video on GitHub; if GitHub shows **View raw** instead of a player, use **Download** and play the file on your computer.

**Checklist.** [`checklist/checklist.md`](checklist/checklist.md) names the page and why it was chosen, then lists the checks in a table: what to verify, the expected result, the priority (P1–P3) and the reason for it.

## What Q3Test does: autotests and logging

Q3Test is a Windows app, with a console version, that tests websites and VR players on a real Meta Quest 3 over ADB. It does two jobs.

**Autotests.** The app drives the headset by itself, so nobody has to wear it:

- opens the page in Meta Quest Browser and checks that it loaded without errors;
- starts the video and checks playback, pause and seeking;
- enters VR and measures the frame rate;
- connects a virtual controller to the VR session, presses the buttons of the VR player and checks what each one did.

Each run gives a table of steps, pictures of the panels with numbered buttons, a video of the headset display and the logs. The scenarios are described in [First run](#first-run) and [DeoVR VR player buttons](#deovr-vr-player-buttons).

**Video of an autotest run**: the animation at the top of this page, or the full video (1:53, 21.8 MB, MP4 H.264): [▶ watch](Content/Autotesting%20decoy%20controller.mp4) · [⬇ download](https://github.com/SUPEZ/q3-test-releases/raw/main/Content/Autotesting%20decoy%20controller.mp4)

**Logging.** While you use a page yourself on the **Quest Browser** tab, or while an autotest runs, the app collects:

| What | Where it comes from |
| --- | --- |
| The page's console messages | Quest Browser, over the DevTools protocol |
| Network requests | Quest Browser, over the DevTools protocol |
| Headset metrics CSV: frame rate, stale frames, CPU and GPU load, temperature, once a second | The headset log (logcat); the CSV is created by itself |
| Video of the headset display | Recorded on the headset |
| The headset log | `logcat.txt` in the console version's reports |

Everything is kept in **History**, and the **Performance** tab draws the metrics as a chart. Details: [Quest Browser tab](#quest-browser-tab-logs-metrics-and-video), [Console version](#console-version).

## Quick start

1. **Download.** Get `Q3Test-<version>-win-x64.zip` from [Releases](../../releases/latest), unzip it and run `Q3Test.exe`. If Windows warns, choose **More info → Run anyway**.
2. **Prepare the headset.** Turn on developer mode on the Quest 3, install [Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (`adb`), connect the headset by USB and allow debugging in it. Details: [What you need](#what-you-need).
3. **Connect.** In the bar at the top of the window, choose **USB** and the headset. The app disables the proximity sensor by itself, so the headset does not fall asleep on the desk. For Wi-Fi, press **Enable via USB** and unplug the cable.
4. **Run an autotest.** Open Meta Quest Browser in the headset. On the **Site autotests** tab:
   1. enter `https://deovr.com/`;
   2. choose **DeoVR VR player buttons**;
   3. tick **Close other tabs** and **Record headset video**;
   4. press **Run**.
5. **Look at the result.** After about 5 minutes you have:
   - the table of steps;
   - the **Pictures and presses** folder (panels with numbered buttons, the list of presses);
   - the headset video under **History → Open video**.

To record a session by hand, use the **Quest Browser** tab. Enter an address, tick **Record video** and press **Open and record**. Then press **Stop**: the logs, the network requests, a CSV of the headset's metrics and the video are saved in the history.
<!-- /repository-only -->

## About Q3Test

Q3Test tests websites, WebXR players and VR apps on a real Meta Quest 3. On its own it:

- opens the page in Meta Quest Browser;
- starts the video and presses the player's buttons;
- enters VR;
- presses the buttons of the VR interface with a virtual controller;
- measures the frame rate.

The result is a report with the steps, pictures, a video of the headset display and logs.

The ready builds are on the Releases page; the source code is closed.

## Download

The latest version is on the **[Releases](../../releases/latest)** page.

| File | What it is |
| --- | --- |
| `Q3Test-<version>-win-x64.zip` | The app with a window for Windows 10/11 (64-bit). **Start with this one** |
| `q3test-cli-<version>-win-x64.zip` | The console version for Windows: runs without a window, servers, CI |
| `q3test-cli-<version>-linux-x64.tar.gz`, `…-linux-arm64.tar.gz` | The console version for Linux (a PC, mini PC or Raspberry Pi next to the headset) |
| `SHA256SUMS.txt` | Checksums of the archives |

You do not need to install .NET: it is already inside the executable.

## What you need

1. **A Meta Quest 3 in developer mode.**
   1. Turn the mode on in the Meta Horizon app on your phone: *Devices → your headset → Developer settings → Developer mode*.
   2. Connect the headset to the computer by USB.
   3. In the headset, allow USB debugging. Ticking "Always allow from this computer" saves you the question next time.
2. **ADB.**
   1. Download [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) and unzip it, for example to `C:\platform-tools`.
   2. Add that folder to `PATH`, or put the path to `adb.exe` into the `Q3TEST_ADB` environment variable.
   3. Check: `adb devices` must list the headset as `device`.
3. **Wi-Fi (optional).** The computer and the headset on the same network, if you want to work without a cable.

## Install and start

1. Unzip `Q3Test-<version>-win-x64.zip` into any folder and run `Q3Test.exe`.
2. Windows may say "Windows protected your PC": the app has no paid code signature. Choose **More info → Run anyway**.
3. To update, replace `Q3Test.exe` with the new one. Settings, history and your own checks live separately in `%LOCALAPPDATA%\Q3Test` and stay.

The interface switches between English and Russian.

## First run

1. **Connect the headset.** In the bar at the top of the window, choose **USB** and the headset.
   - The Meta Quest Browser tabs are found on their own; the **↻** button refreshes the list.
   - If the browser is closed in the headset, open it and press **↻**.
2. **Without a cable.** While the headset is on USB, press **Enable via USB**. Q3Test turns on ADB over Wi-Fi, finds the headset's address and connects; then you can unplug the cable. Repeat this after the headset restarts.
3. **The headset stays ready.** With **Disable on connect** ticked (the default), the proximity sensor is disabled as soon as the headset connects, so it does not fall asleep when nobody wears it. Every 15 seconds the app checks the headset:
   - a headset that fell asleep is woken, and its sensor disabled again;
   - a headset that stopped answering is shown in the connection bar;
   - over Wi-Fi, the last address is tried again every 30 seconds.

   If you turn the sensor back on with the button, the app leaves it alone until the headset reconnects. On closing, the app turns the sensor back on.
4. **Run the checks.** On the autotests tab, enter the site address, choose a scenario and press **Run**.

| Scenario | What it checks |
| --- | --- |
| Quick check | The page opened without errors, the player was found |
| Playback | The video starts, does not buffer, pause and seeking work |
| VR | Entering VR, frame rate, video in VR, the controller |
| All checks | Everything together, including leaving VR |
| **DeoVR VR player buttons** | The virtual controller presses every visible button of DeoVR's VR player and checks that each one worked |

Next to the **Run** button:

- **Record headset video** records the headset display during the run.
- **Close other tabs** closes every Quest Browser tab except the selected one before the run. Turn it on for VR checks: old pages get in the way of WebXR.

You do not have to wear the headset during the run: on deovr.com the app enters VR by itself. The headset must be on and its display must not go dark; see "Troubleshooting" for how.

## Quest Browser tab: logs, metrics and video

The **Quest Browser** tab records what happens on a page while you use it yourself:

1. Enter an address.
2. Tick **Record video** if you want the headset display recorded.
3. Press **Open and record**.
4. When you are done, press **Stop**.

The recording is saved in **History**:

- **Logs** and **Network**: the page's console messages and requests.
- **Performance**: a CSV of the headset's metrics is created by itself from the headset log. It has the frame rate, stale frames, CPU and GPU load, and temperature, once a second. The chart shows it at once; **Import CSV…** is only needed for files from other tools.
- **Open video**: the headset display, if **Record video** was ticked. It is the same setting as **Record headset video** on the autotests tab.

The autotests save the metrics CSV the same way.

## DeoVR VR player buttons

The **DeoVR VR player buttons** scenario shows that the app drives the VR player with nobody in the headset.

1. The app opens a free video on deovr.com and enters VR.
2. It connects a **virtual controller** to the VR session. The site takes it for a real one.
3. The app reads the pictures of the VR player's panels, finds the buttons on them and presses each one.
4. After every press it checks the result:
   - pause and play;
   - sound off and on;
   - volume: a press in the middle of the slider and at its end;
   - seeking to 50 % and to 10 % of the video;
   - the settings, projection and video info menus open and close;
   - next and previous video;
   - the strip under the player: hiding the panels, the hint, the profile.
5. Buttons that leave VR or change the account are not pressed: "Exit VR", "back", "Sign Out", like, "add to playlist", subscribe, links to site pages. They are marked grey in the pictures.

The result:

- **The table of steps** in the window. The "DeoVR player buttons in VR" check says how many buttons worked.
- **The "Pictures and presses" button** appears after the run; for earlier runs it is on the **History** tab. It opens the folder with:
  - `panel-*.png`: every panel and menu with numbered buttons. Green: pressed and reacted; yellow: pressed, no visible reaction; grey: skipped on purpose;
  - `presses.txt`: what changed after each press;
  - `buttons.txt`: the result for the player buttons;
  - `headset-before.png` and `headset-after.png`: the headset display before and after.
- **The headset video**, if recording was on: **History → Open video**. The virtual controller's ray is not in the video: only the site sees it. The presses show in the player's answers: menus open, the video pauses, the video changes.

Two buttons give a warning rather than an error:

- **Recenter** turns the scene to where the head looks. The headset does not move, so nothing visible changes.
- **Quality** lights up under the ray, but DeoVR does not open the quality list in VR mode.

The whole scenario takes about 6 minutes.

## Your own checks

You can add checks yourself without the app's source code. Samples and a guide are in the `checks` folder of the archive. The window reads your checks from `%LOCALAPPDATA%\Q3Test\checks`; choose another folder with **Folder…** in the **Custom checks** block.

- **JavaScript.** A `*.check.js` file shows up in the list as soon as it is saved. `ExampleVrPanel.check.js` presses buttons in VR.
- **C#.** You need the .NET 10 SDK. Copy the whole `checks` folder and run `dotnet build checks/csharp`; the library goes to `checks/plugins`. The build contract, `checks/lib/Q3Test.Automation.dll`, holds type descriptions only, no code. Rebuild the plugin after updating Q3Test.

Details are in `checks/README.md` (in Russian for now).

## Console version

It does what the window does, without a window: for scheduled runs, for a server next to the headset and for CI.

```powershell
q3test devices
q3test list
q3test web --url https://deovr.com/ --close-tabs --scenario vr --record-video --report-dir reports
q3test web --url https://deovr.com/ --close-tabs --tests DeoVrVrPlayerButtonsTest,VrInterfaceExploreTest,VrExitTest --report-dir reports
q3test run --config q3test.json --report-dir reports
```

- `q3test --help` lists every command and option. Add `--lang en` (or set `Q3TEST_LANG=en`) for English output and reports.
- `q3test.example.json` in the archive is a sample set of sites and apps for `run`.
- **Linux:** after unpacking, run `chmod +x q3test`. To reach the headset over USB without root, copy `51-meta-quest.rules` to `/etc/udev/rules.d/` and add the user to the `plugdev` group.

The report folder gets:

- `report.html`, one page with all steps;
- `junit.xml` for CI;
- pictures of the headset and the page;
- `attachments/`: panel pictures and presses;
- `video.mp4`: the headset video, if recording was on;
- `logcat.txt` and `metrics.csv`.

Exit codes:

| Code | Meaning |
| --- | --- |
| 0 | Everything passed |
| 1 | A check failed |
| 2 | Wrong options |
| 3 | Some checks were skipped |
| 4 | The headset, ADB or the browser is unavailable; worth retrying |

> **Proximity sensor.** The `prepare` and `release` commands and the `--ci` mode turn the proximity sensor off and back on, so the headset does not sleep on a desk. If you manage the sensor yourself, do not use them.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The headset is not in the list | `adb devices` must show `device`. If it says `unauthorized`, put the headset on and allow debugging. Reconnect the cable |
| No browser tabs | Open Meta Quest Browser in the headset and press **↻** |
| Entering VR fails with `NotSupportedError` | Quest Browser is stuck. Restart it: `adb shell am force-stop com.oculus.browser`, then open it again |
| The headset falls asleep, the picture is dark | Keep **Disable on connect** ticked: the app disables the sensor and wakes the headset. If it is unticked, press **Disable sensor**, or wear the headset |
| "The headset is listed by ADB but does not answer" | Wi-Fi dropped or the headset is restarting. The app tries the last address again every 30 seconds; if that does not help, connect the cable and press **Enable via USB** |
| Wi-Fi is gone after the headset restarted | Connect the cable and press **Enable via USB** again |
| Windows will not start the app | **More info → Run anyway** (the app has no paid signature) |

## What's new

### 1.3.0

- **Disable on connect** (on by default): the proximity sensor is disabled as soon as the headset connects.
- **Headset readiness check** every 15 seconds: the app sees when the headset is asleep or does not answer, wakes it, and reconnects over Wi-Fi.
- **Metrics CSV is created by itself** for every recording and every autotest run, from the headset log. The **Performance** tab shows it at once.
- **Video on the Quest Browser tab**: the **Record video** checkbox works and the video is saved in the history.
- The app name is in the middle of the title bar, the icon in the left corner.

### 1.2.0

- **DeoVR VR player buttons** scenario: the virtual controller presses every visible button of the VR player and checks the logic of each one.
- **VR interface walk-through** check: finds the buttons on the pictures of the VR panels, presses them and goes into the menus. The report gets the panels with numbered buttons.
- **Pictures and presses** button in the window and the `attachments/` folder in console reports.
- **Close other tabs** option in the window and `--close-tabs` in the console.
- Your own C# checks build without the source, against the `checks/lib` contract.

## License

The app is distributed under the terms in `LICENSE.txt`. It is free to use; you may not decompile, modify or redistribute it under your own name. Third-party licenses are in `THIRD-PARTY-NOTICES.txt`.
