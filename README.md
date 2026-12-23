# Summit Sums

**Solve the sum. Clear the obstacle. See how far you can go.**

I built Summit Sums for my children because I believe practising maths should be something they look forward to, not just another worksheet. It's a small, free adventure runner for families and classrooms, combining quick arithmetic with exploration, unlockable fantasy characters and a little friendly competition.

![Summit Sums woodland gameplay](docs/woodland.png)

## What's new in 1.1.0

- Six varied environments across woodland valleys, sandstone canyons and alpine mountains: Blender-authored terrain, richer vegetation, water, ruins, and obstacles.
- Reworked fantasy runner models, materials, rigging, and movement, with a more unified painterly colour palette.
- Updated menu, readable outlined text, heart indicators, and better selection highlights.
- Rendering and course-update optimisations to reduce unnecessary work. Performance varies by Mac and settings.

[Watch the 20-second gameplay trailer](https://github.com/artnames/summit-sums/releases/tag/v1.1.0).

## Play

Summit Sums is free to play, with no adverts, purchases or accounts. Scores and unlocks are stored locally on your computer.

- Download the Mac build from [Releases](https://github.com/artnames/summit-sums/releases) (version 1.1.0).
- Extract the complete ZIP into a folder you own and read the included instructions.
- Double-click `Play Summit Sums.command` in the extracted folder, select a year group and difficulty, then press Enter to begin. Keep the launcher alongside the app.

This release targets Apple silicon Macs (macOS 14 or newer; tested on macOS 15.8.3). Windows, Intel Mac and browser versions have not been tested.

### Maths and difficulty

Choose **Fixed Year** (Year 1–6), or **Evolution** to start at a selected year and progressively advance to Year 6. The scenery changes every five questions by default; this can be adjusted from two to twelve. Questions are arithmetic practice, not a comprehensive curriculum assessment.

| Mode | Answer window | Points factor |
|---|---:|---:|
| Easy | 7 seconds | ×0.5 |
| Medium | 5 seconds | ×1 |
| Hard | 3 seconds | ×2 |

The runner moves automatically. Enter the answer and press Enter to clear each obstacle. An incorrect answer or timeout costs a life; you have three lives. Pause using Esc; resume, return to the main menu or quit. Time spent paused does not count against the answer window.

### Points and rewards

Points = distance travelled × active year group × difficulty factor. Evolution applies the multiplier for each segment at the current year rather than retrospectively awarding higher points for earlier questions.

Enter three arcade-style initials to save your score in the local top ten. Unlock five bonus characters by achieving a single-run score of 250, 500, 1,000, 1,500 or 2,000 points. Parents can use **Reset Progress** on the main menu to clear scores and character unlocks (the game keeps a local recovery backup).

![Choose difficulty and a runner](docs/menu.png)

![Solve a maths question](docs/quiz.png)

<details>
<summary>More gameplay screenshots</summary>

![Sunstone Canyon](docs/canyon.png)
![Alpine environment](docs/alpine.png)
</details>

## Technical notes

Created with Unreal Engine 5.9 and Blender. The downloadable Mac app includes the runtime it needs; you do not need to install Unreal Engine or Blender to play. This repository is the release and documentation home. The editable project and development files remain separate.

This is an early family project, tested on an Apple silicon Mac. The app is not Apple-notarised; a parent should review the download and macOS security notices before running it.

## Credits and permissions

This is an independent family education project, not a commercial NexArt product. It takes broad inspiration from colourful adventure games, with original character and environmental art alongside freely licensed source assets.

See [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Unreal Engine and third-party material retain their own terms.
