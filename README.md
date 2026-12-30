# Apex Swarm: Evolution

A 2v2 sci-fi swarm strategy game for Windows and Linux. Start with a handful of Skitterlings, evolve through 18 tiers of
units, and defend your Drop Frigates. Play with friends, with bots filling any empty seats.

**[Download for Windows](https://github.com/GoochMcTaint/ApexSwarmEvolution/raw/main/apex-swarm-windows.zip)** ·
**[Download for Linux](https://github.com/GoochMcTaint/ApexSwarmEvolution/raw/main/ApexSwarm-Linux.AppImage)**

![A late battle between giant units](images/battle.png)

![An early swarm battle](images/swarm.png)

## Install

### Windows

1. Download `apex-swarm-windows.zip` from the link above.
2. Extract the whole folder. The game needs the `.dll` file next to it.
3. Open `ApexSwarm.exe`. Windows may warn that it doesn't recognize the app, because it isn't signed.

### Linux (64-bit)

1. Download `ApexSwarm-Linux.AppImage` from the link above. The whole game is in this one file.
2. Allow it to run: right-click it, open Properties, and turn on "Executable as program" (or similar). In a terminal:
   `chmod +x ApexSwarm-Linux.AppImage`
3. Double-click it, or run `./ApexSwarm-Linux.AppImage`. If it complains about FUSE, add `--appimage-extract-and-run`.

## Play with friends

One person clicks **Host a game for friends** and shares the 6-character code. The others click **Join a friend** and
type it in. Everyone needs the same version. The match runs directly between your computers, so players in a game can
see each other's IP addresses.

## Controls

| Input | What it does |
|---|---|
| Left-click, or drag a box | Select. Shift adds more |
| Double-click a unit | Select all of that type on screen |
| Right-click | Move, or attack the enemy you clicked |
| A, then left-click | Attack-move |
| S | Stop |
| F2 | Select your whole army |
| Ctrl+1 to 9, then 1 to 9 | Save and recall a group |
| Tab | Select your next Drop Frigate |
| R, then left-click | Set a rally point for new units |
| Mouse at a screen edge, or arrow keys | Look around |
| Mouse wheel | Zoom |
| Space | Pause (with friends, only the host can) |
| M | Sound on or off |
| F11, F10 | Full screen or window, leave the match |

## How to win

Destroy both enemies' turrets and Drop Frigates, or be the first to reach 5 million points. After 10 minutes, overtime
begins and every turret starts to fail.

Made with [Godot](https://godotengine.org).
