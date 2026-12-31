# Project KBS

*The old gods are dead and the new ones are basking in victory, but mortals are already plotting the next war over what to believe.*

Project KBS is a turn-based tactical combat game inspired by Disciples II. Its factions fight in very different ways, each built around its own strengths and tricks.

This is an early demo focused purely on tactical combat.

## Screenshots

| | |
|:-:|:-:|
| ![Screenshot 1](screenshots/01.jpg) | ![Screenshot 2](screenshots/02.jpg) |
| ![Screenshot 3](screenshots/03.jpg) | ![Screenshot 4](screenshots/04.jpg) |
| ![Screenshot 5](screenshots/05.jpg) | ![Screenshot 6](screenshots/06.jpg) |
| ![Screenshot 7](screenshots/07.jpg) | ![Screenshot 8](screenshots/08.jpg) |

## In this demo

Five factions, each with a reduced roster of 4 unit types and its signature mechanics:

- **Empire:** healing, defensive infantry and flanking cavalry
- **League of Resistance:** battlefield control through paralysis and poison, backed by defensive infantry
- **Demonic Legion:** huge, powerful demons, strong magic and aggressive infantry
- **Underground Kingdom:** slow but tough troops with heavy burst damage
- **Quemin:** glass cannons relying on action chains, combos, flight and ranged attacks

Also included:

- 1 neutral unit type
- Single battles against the AI, about 2–10 minutes each
- Music, sound and visual effects
- Game settings and in-game help, including controls

## Not in the demo yet

- The strategic layer
- A campaign
- Saving and loading

One goal of this demo is to find bugs. If something breaks or behaves strangely, please report it (see *Bugs and feedback* below).

This repository holds demo builds and bug reports only. Source code is not published here.

## Download

Get the latest build from the [Releases](../../releases) page.
Do not trust copies from other places.

## How to run

1. Download the archive and unzip it.
2. Run `KBS.exe`.

The build is not code-signed, so Windows SmartScreen may show a warning.

## Verify the file

Compare the SHA-256 with the one in the release notes:

    certutil -hashfile <file.zip> SHA256

## Bugs and feedback

Please open an [issue](../../issues). Include the build version,
steps to reproduce and your OS and GPU.

## License

Free to play for non-commercial purposes. See [LICENSE](LICENSE).

Project KBS uses Unreal® Engine. Unreal® is a trademark or registered trademark of
Epic Games, Inc. in the United States of America and elsewhere.
Unreal® Engine, Copyright 1998 – 2026, Epic Games, Inc. All rights reserved.
