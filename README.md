<div align="center">

# Momentum: MOBA Manager

**Build and manage a professional esports team: drafts, tactics, transfers, finances, and a world that keeps moving without you.**

![Alpha](https://img.shields.io/badge/status-private%20alpha-e0457b?style=flat-square)
![Windows](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-3b82f6?style=flat-square)
![Latest release](https://img.shields.io/github/v/release/momentum-moba-manager/momentum-moba-manager-releases?style=flat-square&label=latest&color=f08c3a)

<br>

<a href="https://github.com/momentum-moba-manager/momentum-moba-manager-releases/releases/latest/download/Momentum-MOBA-Manager-Setup-x64.exe">
  <img src="https://img.shields.io/badge/DOWNLOAD%20FOR%20WINDOWS-v0.0.16-f08c3a?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" height="48">
</a>

<sub>Version 0.0.16 · released 2026-12-23 · <a href="https://momentum-moba-manager.github.io/momentum-moba-manager-releases/">website</a> · <a href="https://github.com/momentum-moba-manager/momentum-moba-manager-releases/releases">all releases</a></sub>

</div>

---

## What it is

Momentum is a management sim in the spirit of Football Manager, set in the professional League of Legends scene. You're the coach: pick a club, shape the roster, set the strategy for every series, and watch a full match engine play it out.

- **Real match simulation.** Laning, ganks, sieges, neutral objectives, and team fights play out on a simulated map, calibrated against real pro play.
- **Draft and tactics.** Ban/pick with Fearless Draft across Bo1, Bo3, and Bo5 series, then a plan for the team and for each player.
- **A living world.** Every Tier 1 league runs its season around you, with international events and athletes who grow, peak, retire, and get replaced by new talent.
- **The business side.** Contracts, free agency, wages, sponsors, and prize money.

## Install

1. Click **Download for Windows** above. It always downloads the newest build.
2. Run `Momentum-MOBA-Manager-Setup-x64.exe`. It installs for your user only and doesn't need administrator rights.
3. **"Windows protected your PC"?** The installer isn't code-signed yet, so SmartScreen doesn't recognize it. Click **More info**, then **Run anyway**.

You don't have to check back for new versions: the game tells you on startup when a newer build is out.

**Requirements:** Windows 10 or 11, 64-bit. Microsoft Edge WebView2 is required, and the installer sets it up automatically if it's missing.

## Alpha notes

This is an early, private build shared with a few friends for feedback. Expect rough edges and missing features. Saves from one version may not load in the next.

Found a bug or have an idea? Tell me directly. That's the whole point of this alpha.

## Report a bug

1. **Open the game folder.** In a career, click the gear icon, then the **Game folder** button.
2. **Attach the log** from the `logs` folder: `game.log` is the current or last session. The game starts a new log every time it opens, so if you restarted after the bug, attach the newest `game_<date>.log` instead.
3. **Attach your save** from the `saves` folder if the bug happened in a career, so it can be reproduced from the same point.
4. **Say what you did** right before it happened, and what you expected instead.

**The game doesn't start?** Paste `%APPDATA%\com.mmm.moba-manager` into the File Explorer address bar to reach the same folder.

## Usage statistics

To know how many people install and actually play the alpha, the game sends a few anonymous counts to [Aptabase](https://aptabase.com), a privacy-first analytics service. Only when it starts:

- **What's sent:** that the game was installed or started, the game version, your operating system and its version, your system language and the WebView version.
- **What isn't:** no name, account or ID that follows you, and nothing about your careers, saves or settings.
- **What stays on your PC:** `telemetry.json` in the game folder, which only remembers whether this install, week and month were already counted.

**Don't want to send them?** Turn off **Anonymous usage statistics** in the settings, from the Main Menu or the gear icon in a career. Nothing is sent from then on.

## Disclaimer

Momentum is a free, non-commercial, personal project. It isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

During this private alpha the game uses the real names of players, coaches, teams, leagues, and champions for a more immersive test. All of these names, marks, and likenesses belong to their respective owners, and no affiliation or endorsement is implied. Before any public release, every real name and trademarked reference will be replaced with fictional ones. If you own any of this material and want it removed, open an issue in this repository and it will be taken down.
