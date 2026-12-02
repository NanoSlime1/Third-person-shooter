# Shoot Them Up

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-4.26-black?logo=unrealengine)
![C++](https://img.shields.io/badge/C%2B%2B-blue?logo=cplusplus)
![Status](https://img.shields.io/badge/status-finished-green)

A third-person shooter made in Unreal Engine with C++ (about 5,000 lines of code).
Team deathmatch against AI bots with rounds, respawns, weapons, pickups and a full menu system.
My biggest learning project from 2022.

## Latest version
Later I reworked this project: new levels, a new main menu and UI.
Unfortunately, the files of that version were lost, so only these screenshots remain.

<img width="100%" alt="Latest version — main menu" src="https://github.com/user-attachments/assets/5f4f612d-7268-4ac0-bcaf-34a36063e74c" />

<p>
  <img width="49%" alt="Latest version — gameplay" src="https://github.com/user-attachments/assets/34c9ad36-7155-458e-ac93-d0d79e157f4b" />
  <img width="49%" alt="Latest version — rocket launcher" src="https://github.com/user-attachments/assets/a017a612-ee53-4c85-b824-be293f1cf142" />
</p>
<p>
  <img width="49%" alt="Latest version — match finished" src="https://github.com/user-attachments/assets/b79508f6-334f-4fdb-80ca-e0d2151b71a2" />
  <img width="49%" alt="Latest version — pause" src="https://github.com/user-attachments/assets/cbbd9a58-5761-4c89-8b30-0d526cb7dd6d" />
</p>

## This repository
The version in this repository is the earlier one.

<p align="center">
  <img width="720" alt="Rocket launcher" src="https://github.com/user-attachments/assets/5d71a480-962c-4cf7-895f-a9565bd40941" />
</p>

<p>
  <img width="49%" alt="Explosion" src="https://github.com/user-attachments/assets/0866aa36-7310-4d3e-b6b4-3b7350b27930" />
  <img width="49%" alt="Game over" src="https://github.com/user-attachments/assets/7884317d-51d6-4535-b9f9-868951124634" />
</p>

## Gameplay
- Team deathmatch against AI bots
- Several rounds with a timer
- Respawn after death with a countdown
- Kills and deaths statistics at the end of the match
- Main menu with level selection
- Pause and mute

## Weapons and combat
- Rifle with aiming and rocket launcher
- Ammo, magazines and reloading
- Extra damage for headshots
- Fall damage, camera shake on hit, health regeneration
- Health and ammo pickups that respawn over time
- Hit effects, bullet holes and sounds depend on the surface

## AI bots
<img width="100%" alt="AI Behavior Tree" src="https://github.com/user-attachments/assets/a4331063-ce44-46a7-b04f-4159f5ede37f" />

- Behavior Tree with custom tasks, services and decorators
- See enemies using AI Perception
- Find the closest enemy, shoot and switch weapons
- Go for health or ammo pickups when needed (EQS)
- Roam randomly around the map when no enemy is visible

## Controls
| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look |
| Shift | Run |
| Space | Jump |
| LMB | Fire |
| RMB | Aim |
| Mouse wheel | Switch weapon |
| R | Reload |
| P | Pause |
| M | Mute |

## How to run
1. Install Unreal Engine 4.26 and Visual Studio with C++ game development tools.
2. Right-click `ShootThemUp.uproject` → Generate Visual Studio project files.
3. Open the project and press Play. The game starts from the main menu.

## What I learned
- C++ gameplay programming in Unreal Engine
- Component-based design (health, weapons, respawn)
- Game modes, rounds, player state and teams
- AI with Behavior Trees, AI Perception and EQS
- UI with UMG widgets: HUD, menu, pause and game over screens
- Visual effects with Niagara, sounds and animations

## Credits
- Character, animations, weapons, effects and sounds — **ShooterGame** sample project by Epic Games
- Built with **Unreal Engine** by Epic Games
