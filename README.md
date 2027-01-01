# Forward Observer

![Status: in development](https://img.shields.io/badge/status-in%20development-d29922)

**[Download for Windows x64](https://github.com/Samizdat-Publications/forward-observer/releases/download/v0.9.1-beta.4/ForwardObserver-Windows-x64.exe)** &nbsp; / &nbsp; [Release notes and checksum](https://github.com/Samizdat-Publications/forward-observer/releases/tag/v0.9.1-beta.4) &nbsp; / &nbsp; [First mission](#your-first-mission) &nbsp; / &nbsp; [Controls](#controls)

You have a map, a radio and a pair of binoculars. Somewhere in the valley, a convoy has left the road. Find it, follow it through the trees and decide what to report when the dust clears.

[![A-10 close air support and a truck racing through a barrage. Watch the gameplay trailer.](showcase/gameplay-preview.gif)](https://samizdatpublications.com/files/forward-observer/#run)

**[Watch the gameplay trailer with captions](https://samizdatpublications.com/files/forward-observer/#run)** (1:07) &nbsp; / &nbsp; [Download 1080p MP4](https://github.com/Samizdat-Publications/forward-observer/releases/download/v0.9.1-beta.4/Forward-Observer-Gameplay.mp4) &nbsp; / &nbsp; [English subtitles](https://github.com/Samizdat-Publications/forward-observer/releases/download/v0.9.1-beta.4/Forward-Observer-Gameplay.srt)

One truck destroyed. Did you call it right? Follow Moving Convoy and A-10 support from the observation post to the replay. The footage comes from two recorded missions. The edit shortens the wait between calls and holds the report so you can read it.

[Making Forward Observer in 58 pictures](making-of/) &nbsp; / &nbsp; [Explore the interactive A-10](https://samizdatpublications.com/files/forward-observer/#model) &nbsp; / &nbsp; [See four replay frames](making-of/#10-what-the-observer-couldnt-see)

[Earlier staged A-10 film in 1440p](https://raw.githubusercontent.com/Samizdat-Publications/forward-observer/main/showcase/film.mp4) &nbsp; / &nbsp; [The valley in daylight, haze and moonlight](https://raw.githubusercontent.com/Samizdat-Publications/forward-observer/main/showcase/valley.mp4)

**New in Windows beta 4** / New scores show the difficulty you played. Choose **USE BEST SEED** on the mission list to copy the number from your best run. Match the difficulty to try the same setup, or change it to see how you do. The game keeps a previous copy of your scores and settings and warns you if it cannot save a score.

**Strike replays** / In Moving Convoy and A-10 support, send your damage report to lock it in. If you hit a vehicle, you can see the strike up close before your grade appears. Press any key to skip. Watch again from the debrief with **INDIRECT FIRE CAM** or **AIR STRIKE CAM**. You can turn automatic playback off in Settings.

**Forward Observer** is a single-player observation and radio simulation by Stewart Gregerson, a former U.S. Army 13F. You stay at the observation post. The crews are voices on the radio, and you judge the damage from what you can see through the smoke. Eleven scenarios range from a guided introduction to a crossing under smoke, a night watch and support from Apaches and A-10s.

## Download and run

1. On a **64-bit Windows PC**, [download ForwardObserver-Windows-x64.exe](https://github.com/Samizdat-Publications/forward-observer/releases/download/v0.9.1-beta.4/ForwardObserver-Windows-x64.exe) (1.25 GB). You can also open [Releases](https://github.com/Samizdat-Publications/forward-observer/releases/tag/v0.9.1-beta.4) and select the EXE under **Assets**. GitHub's automatic source archives contain this page and its media only.
2. Wait for the download to finish. Save the EXE somewhere you can find it and double-click it. The game data is built in. You need no installer, separate data file, Godot editor or account.
3. Use a mouse and keyboard. A Vulkan-capable graphics card with current drivers is recommended. The game starts on **High**. If the view stutters, open **Settings** and try **Balanced** for Medium graphics at 90% 3D resolution.

This is the **0.9.1-beta.4** Windows build. It is unsigned, so Windows may show an unknown-publisher warning. Check that the download came from **Samizdat-Publications/forward-observer**. Compare its SHA-256 with [SHA256SUMS.txt](https://github.com/Samizdat-Publications/forward-observer/releases/download/v0.9.1-beta.4/SHA256SUMS.txt) if you want to verify the file. If the values differ, discard the file. Leave your security protections on.

## Your first mission

1. **Choose Your First Mission** from the mission list. Start the mission and follow the instructor in the upper left. Press **N** to reread the briefing.
2. **Look around.** Move the mouse to scan the valley. Press **B** to raise the binoculars and **B** again to lower them. Use **M** for the map. The tutorial introduces each tool as you need it.
3. **Use the radio.** Press **R**, choose the prompted response and click **Transmit** or press **Enter**. **Space** acknowledges a pending call. Closing the radio gives you the full view again. The clock keeps running with the radio open.
4. **Take a second look.** After a volley you decide what happens next. **Repeat** lets you change the effect when the station offers it. You can switch between smoke, HE and WP within one mission. Aircraft can make another pass after the crew reports back.
5. **File your report.** Press **F1** to pause and compare intact, disabled and destroyed vehicles. Press **F1** again to return to your draft. Choose **End of Mission**, complete the report, then transmit it.
6. **Read the debrief.** The objective and the letter grade are separate. **Details** explains where you gained or lost points for accuracy, speed, procedure and expenditure. Choose **Missions** to return to the roster or replay the same seed to compare your result.

![The mission list with Danger Close selected and the valley behind the menu](docs/media/roster.jpg)

## Controls

| Key or mouse | Action |
| --- | --- |
| Mouse movement | Look around |
| **B** or hold **right mouse** | Toggle binoculars or take a quick look |
| **F** | Raise or lower the rangefinder when equipped |
| **Left mouse** / **wheel** / **X** | Measure, change zoom or switch the rangefinder view |
| **C** | Compass |
| **M** / **N** | Open the map or read the briefing |
| **R** or **Tab** | Open or close the radio |
| **Enter** / **Space** | Transmit the selected response or acknowledge a call |
| **F1** | Pause in the Field Guide, then return to the same view or draft |
| **Esc** | Close a panel, then pause from the post |
| **F12** | Save a screenshot |

## What to try next

| Missions | What changes |
| --- | --- |
| Grid Mission / Danger Close | Try a solo assignment, then work with friendly troops nearby. Try **Normal**, seed **1003** for a repeatable Danger Close run. |
| Moving Convoy / Tracks in the Valley | Follow a moving group or distinguish two tracked vehicle types. Try Tracks on **Normal**, seed **1002**. |
| Smoke Screen / Night Observation | Watch the crossing countdown or work with limited visibility. In Smoke Screen the goal is at least 80% coverage during the crossing. You still choose when to report. |
| Mortar Hunt / Hold the Valley | Search the landscape, then try a longer defense. Choose **Continue** at the interim results to play the next wave. |
| Apache Support / CCA / A-10 Support / CAS | Work with helicopter or fixed-wing crews. Listen for their report before choosing another pass or closing out. |

## From the post

Select any image for the full-size capture.

| Rangefinder / Tracks in the Valley | Map and drawing tools |
| --- | --- |
| [![Three tracked vehicles seen through the rangefinder](docs/media/tracks.jpg)](docs/media/tracks.jpg) | [![Contour map of the valley with the tool palette open](docs/media/map.jpg)](docs/media/map.jpg) |
| **Radio / Changing the effect** | **Smoke Screen / Crossing clock** |
| [![The tutorial radio with Repeat and WP selected](docs/media/radio.jpg)](docs/media/radio.jpg) | [![Crossing countdown and radio at the observation post](docs/media/crossing.jpg)](docs/media/crossing.jpg) |
| **Night Observation** | **Debrief / Reviewing the result** |
| [![A village through binoculars in low light](docs/media/night.jpg)](docs/media/night.jpg) | [![The tutorial score and breakdown after a successful mission](docs/media/debrief.jpg)](docs/media/debrief.jpg) |

### Disabled or destroyed?

A stationary vehicle may still be intact. The Field Guide lets you compare the same vehicle from the same angle. Look for paint showing through the smoke on a disabled vehicle and the blackened hull on a wreck. The report keeps the types separate.

![Four rows of vehicles. Each row shows intact, disabled and destroyed from left to right.](docs/media/guide.jpg)

## Help and feedback

- **The download looks too small.** Check the filename. The playable release is one EXE of 1,253,238,536 bytes. A ZIP from the green Code button contains the public documentation and media.
- **The game doesn't open.** Check your Windows architecture, the file hash and the graphics driver. There is no browser, Mac or Linux build in this release.
- **The radio is waiting.** Look for a pending acknowledgement or select a response before pressing Enter. If you are looking at the valley, reopen the radio with R.
- **Where are my results?** Settings and best results are saved locally. F12 captures go in the `screenshots` folder under `%APPDATA%\Godot\app_userdata\Forward Observer`.
- **Found a bug?** [Open an issue](https://github.com/Samizdat-Publications/forward-observer/issues/new) with the mission name, difficulty, seed, graphics preset, Windows version and what you saw. A screenshot and the last few actions help reproduce it. Remove personal details before posting.

## How it was made

Godot 4.7.2 and GDScript run the valley, radio and scoring. The observation post, vehicles and aircraft were modeled in Blender. The team used in-engine captures to build the Field Guide and compare the same vehicles in different states. Radio voices and much of the sound design use ElevenLabs. Claude and Codex assisted with production and testing.

This repository distributes the Windows game and its player guide. The development source is private. See [credits and third-party notices](ASSETS.md) for Godot, the fonts, texture artists and sound credits. The [documentation license](LICENSE) covers the writing only.
