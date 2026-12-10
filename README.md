# RaceSim Garage

**One place for your sim racing games.** RaceSim Garage starts your game together with the programs you race with (Pit House, CrewChief, SimHub, Content Manager…), shows online races that are about to start, collects sim racing news, finds tools and mods for each game, and searches dozens of sim racing shops at once.

Free, for Windows 10 and 11 (64-bit), in 12 languages.

### [⬇ Download the latest version](../../releases/latest)

![Games](docs/games.jpg)

## Features

### Games
- **Scan** finds your racing games in all Steam libraries and in Epic Games, with cover art. You can also add any game by hand.
- **One click to race.** Each game has its own list of programs that start along with it, such as your wheel software, overlays, voice engineer and dashboards. A badge shows whether a program works with that game, and programs can close by themselves when you stop playing.
- **Hardware for any brand.** RaceSim Garage finds the software of Moza, Fanatec, Simagic, Simucube, Logitech, Thrustmaster, Heusinkveld, Asetek and Conspit. You can open it or start it with a game, and the app explains how to let it switch profiles per game.
- **Play time** for each game, this week and in total. The total also includes your Steam play time.

### Race Agenda
Online races that are running now or start soon, only for the games you own. Filter by game, class or today only, star your favourite series and get a Windows notification 15 minutes before a race. Schedules come from [Low Fuel Motorsport](https://lowfuelmotorsport.com), and racecontrol.gg, iRacing, SimGrid and RaceRoom Competitions are one click away.

![Race Agenda](docs/agenda.jpg)

### Tools & mods
About 30 recommended programs (overlays, telemetry, coaching, VR, hardware, streaming) for the games you own. RaceSim Garage shows which ones you already have and **tells you when a newer version is out**. Downloads come only from the official website or GitHub release, and RaceSim Garage never runs them for you. It also shows mods for BeamNG.drive and Steam Workshop games, and legal mod sites for each game.

![Tools & mods](docs/tools.jpg)

### News
Headlines from Steam for every game you own, plus sim racing sites such as Traxion.gg, Coach Dave Academy, BoxThisLap, OverTake and Boosted Media. Filter by games, software or hardware, search, or read the latest news for each game next to its Start button.

![News](docs/news.jpg)

### YouTubers
A guide to sim racing channels on YouTube: reviews and hardware, races, tips and coaching, news, communities and official game channels, in English, Dutch and German. Filter by type, language or your own games, let **Surprise me** pick a channel you don't know yet, star your favourites, or add a channel yourself. The list lives in [`channels.json`](channels.json) in this repository, so it grows without an app update. **Know a good channel?** [Suggest it](../../issues/new?title=Channel%20suggestion%3A%20).

### Shops
- Search for a product **in dozens of European sim racing shops at once**, with photo, price and discount. Sort by lowest price or biggest discount.
- **Price alert:** ring the bell on a product and you get a notification when its price drops.
- Sim racing shops and sim rig brands around the world, and racing games on sale on Steam.

![Shops](docs/shops.jpg)

### And also
- Runs quietly in the system tray, can start with Windows, and updates itself with one click.
- Back up all your settings to a zip and restore them later.

## Install

1. Download `RaceSimGarage-Setup-<version>.exe` from the [latest release](../../releases/latest).
2. Run it. It installs for your user only and does not need admin rights.

**"Windows protected your PC"?** The installer is not code-signed yet, so Windows SmartScreen may warn you about an unknown publisher. Click **More info** and then **Run anyway**. If you'd rather wait, the warning goes away once the installer is signed.

To uninstall, go to Windows **Settings > Apps**. Your settings stay in `%APPDATA%\RaceSimGarage` and are only removed if you delete that folder.

## Privacy and safety

- No account, no ads, no tracking. RaceSim Garage does not send anything about you anywhere.
- Your settings are stored only on your PC.
- The app only fetches public information: game details and news from Steam, race schedules from Low Fuel Motorsport, prices from the shops' own websites, and versions from GitHub.
- Other programs are only started, never changed, so your wheel software's settings are left alone. The one exception is a settings file you choose yourself, which RaceSim Garage puts in place before a game starts; it keeps a backup of the original.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). Please include your Windows version and what you were doing.

## Good to know

RaceSim Garage is an independent hobby project. It is not affiliated with or endorsed by any of the games, brands, shops or services it shows. All names and logos belong to their owners. Prices come straight from the shops, and the price at checkout is what counts.

The source code is kept in a private repository; this repository holds the installers. RaceSim Garage checks it for new versions.
