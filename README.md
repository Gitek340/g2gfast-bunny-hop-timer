<div align="center">

# 🐇 Bunny Hop Timer: Speedrun Boost for Windows

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Gitek340.github.io/g2gfast-bunny-hop-timer/)

[![users](https://img.shields.io/badge/USERS-246K-14b8a6?style=flat-square&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-SCRIPT-2dd4bf?style=flat-square&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_10_%7C_11-0d9488?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-PRODUCTION-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Bunny Hop Timer is a 3D Godot timer built for speed runners who chase clean lines and fast splits, featuring both Bunny Hop and Surf Timer maps under one roof. It leans on @modcommunity's Dot assets, with servers deployed straight onto the gaming platform so you can jump into a run without standing up your own backend. Every timer, zone, and movement quirk is open for tinkering — the kind of project that invites you to poke at the source and make it yours. Whether you're tuning air acceleration or just grinding for a personal best, the course is yours to master.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**🕒 Split-second truth:** Every run is timed by the engine itself, from the instant your boots leave the start zone to the frame you cross the finish. Ticks are counted, not guessed, so your personal best is a number you can trust.

- **🐇 Bunny Hop, tuned in:** Auto-hop, air acceleration and strafe physics use the classic units and settings the scene has always spoken. Hold jump, carve your arcs, and let the map decide how fast you're allowed to go.

- **🌊 Surf Timer, front and center:** Dedicated surf tracks with staged runs and bonus routes. Ride the ramps, respect the clips, and chase the amber stage markers all the way to the red finish.

- **🏁 Stages, bonuses and checkpoints:** Some tracks break into stages, some hide bonus routes off the main line. Practice checkpoints let you drill a single ramp over and over until it's muscle memory.

- **🎨 Dot-native presentation:** Built on @modcommunity's Dot assets, so the world looks and feels like it belongs. Zones glow in their own colors — green start, red finish, amber stages, cyan and magenta bonuses — and you can switch the boxes off whenever you want a clean view.

- **👻 Ghost of the record:** The server's best run plays back as a visible ghost, so you can watch the line that made the record and learn from it rather than guess at it.

- **🧭 Style runs for the bold:** Take on a track normal, sideways, half-sideways, backwards, low gravity or prebhop. Each style keeps its own leaderboard, so a sideways clear is its own trophy. Runs made with staff assistance are never recorded — the board only honors honest feet.

- **🗺️ A map catalogue that grows:** Import BSP version 20 maps straight from the source, and the importer reads each map's own zones and stage names. Maps missing zones can be drawn in with the zone editor or written into a small zone file — no restart needed to pick up new arrivals.

- **⚙️ Every knob in reach:** Movement lives in familiar settings you already know, and each config field is exposed as a setting, a command-line argument and a live console variable. The workbench panel edits the same values, and a dedicated server refuses to boot on a bad value instead of limping along.

- **🧪 Tested where it counts:** A headless suite drives the movement, the timer, the zones and bots on every built-in map, plus a networked client-and-server pass and a real dedicated boot. Rough edges happen — but they get caught before they reach your run.

- **🛠️ Modder-friendly by design:** Maps, zones, styles and rotation files are plain, readable formats you can edit by hand. Drop in new tracks, tweak the tuning, or build on the Dot foundation — the is meant to be taken apart and put back together your way.

## Installation

Getting the timer onto your machine is the easy part — the hard part is deciding which map to lose an evening to first.

**Unpack the drop.** Grab the release archive and pull it into a folder you'll remember. Inside you'll find the timer, the bundled Dot assets that give the project its look, and the map staging area waiting for your first imports.

**Bring in your maps.** Drop the BSP files into the inspirations folder, then run the standard map import tooling to pull them into the map catalogue. Collision comes from the brushes, not from what your eyes tell you, so ramps and clips behave the way the original mapper intended. Zones usually come along for the ride; for maps that forget to name their start and end, the in zone editor (Z) lets you draw them on the floor with a snapped marker.

**Point the platform at your build.** The project is a Godot, so open it in the engine and let it verify the scene tree and scripts load clean. Servers cook their own settings from the config files and cvars you provide — movement values, rotation lists, and toggles all layer in the documented order, weakest first, so your changes stick without fighting defaults.

**Go live.** Deploy onto the gaming platform as you would any Godot server build, let the rotation file name the maps you want on offer, then jump in and press N to pick a style. The timer takes it from there.

If a map refuses to appear, check that the import finished cleanly and that it lives where the catalogue expects it. If your zones vanish, remember that offline runs write theirs to the user directory — the will prefer those on your next launch. And if the whole thing feels a little rough around the edges, that's expected: this is a modder's garden, not a polished showroom, and your bug reports are how it grows.

Welcome aboard. See you on the leaderboard.

## Compatibility

This timer is built to run alongside the Dot ecosystem the community already knows and loves, so dropping it into your existing setup feels less like installing something new and more like flipping on a light in a room you've mapped a thousand times. The dedicated servers behind it have been field-tested on the gaming platform, which means the timing logic, zone triggers, and ghost replays have all seen real traffic before they ever landed in your hands.

Bunny hop and surf maps from the wider community are welcome here — the importer speaks BSP version 20 fluently, so anything built with the classic toolchain should slot right in. If a map hands its zones to the properly, they'll appear the moment it loads. If it doesn't, the zone editor is one keystroke away, and you can draw your own start, finish, stages, and bonuses without ever leaving the course. The asset library from @modcommunity's Dot project is baked into the core, so the look and movement language remain consistent with the maps and servers you're already running.

Because the whole thing is a Godot project, it plays nice with other Godot-built tooling — you can pull individual pieces into your own server config, lean on the workbench tuning panel to reshape movement on a per-map basis, or wire up your own commands on top of the exposed cvars and console surface. Nothing here assumes you're locked into a single workflow; the aim is to be a plain, open playing field where the tools meet you where you are.

One honest caveat worth carrying with you: nothing in this build has been frictionlessly polished for every client and every map the community might toss at it. The headless suites cover the terrain well, but real players have a way of finding friction that test cases never will. If your setup disagrees with it, that's useful information — surface it, and the rough edges get filed down.

Treat the timer as your companion rather than your referee: it watches, it records, it runs back the ghost, but it doesn't gatekeep the fun. Map makers and server admins are the first class of citizen here, so every layer — config, cvars, panels, and the zone editor — is exposed and editable on purpose, not as an afterthought.

## Credits

Every rocket-jump across a gap and every perfect surf line in this timer exists because a handful of people shared their craft with the world.

**The Dot Foundation** — @modcommunity's Dot assets form the spine of this project. The movement, the server stack, the map pipeline — all of it stands on that groundwork. If you enjoy the feel of a clean bunny hop here, raise a glass to the folks who built the bricks.

**The Mappers** — surf and bhop courses are labors of love, drawn brush by brush. Every ramp angle, every teleport trigger, every spawn point was placed by someone who wanted you to have a good run. Imported maps keep their original credit where the metadata allows.

**The Speedrunning Community** — the conventions, the timing standards, the idea that a run should be fair and verifiable — this timer borrows all of it. The genre's collective wisdom shaped every design decision.

**You, the Runner** — the timer only matters when someone is chasing a number. Your splits, your fails, your clutch finishes — that's the whole point.

Want your name here? Contribute a map, an asset pack, or a clean pull request and join the roster.

## License

This project is released under the MIT License — an open, permissive arrangement that lets you study, remix, repackage, and redistribute the code, whether you're polishing your own speedrun server or folding pieces of it into something entirely new. The only ask is that the original copyright notice and this permission text travel with any copy or substantial portion you share. No strings, no gatekeeping: take the timer, bend the movement, make it yours.

Ship it modified. Ship it embedded. Ship it in a bundle with your own maps and your own rules. As long as the notice stays attached, the door is open.

The software comes as-is, with no warranty of any kind — express or implied — including merchantability, fitness for a particular purpose, and non-infringement. The authors and copyright holders accept no liability for claims, damages, or other obligations arising from the software or its use, whether in contract, tort, or otherwise. In plain terms: run it, race it, build on it, and if something breaks, that's the nature of the craft — no blame lands on the hands that made it.

Copyright notices should be preserved in source distributions and reproduced in documentation or credits accompanying binary distributions. That's the whole of the obligation, and the whole of the spirit: the community keeps what the community builds.