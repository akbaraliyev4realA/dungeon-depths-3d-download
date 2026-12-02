# Dungeon Depths 3D

A first-person dungeon crawler for Windows, written in pure Java 17. The 3D view is drawn by its own raycaster, with no game engine. Pick a Warrior, Mage or Rogue, fight your way down five floors and defeat the Bone Tyrant.

![First-person view with a skeleton and the hero's dagger](images/first-person.png)

## Download and play

**[Download the latest version](https://github.com/akbaraliyev4realA/dungeon-depths-3d-download/releases/latest)** and pick one file:

| File | What it is |
|---|---|
| `DungeonDepths3D-Setup-1.0.0.exe` | Installer. Double-click it, then start the game from the Start menu. |
| `DungeonDepths3D-windows-portable.zip` | No install. Unzip anywhere and run `DungeonDepths.exe`. |

Windows 10 or 11 (64-bit). You do **not** need to install Java: it is bundled.

### If Windows says "Windows protected your PC"

The game is not code-signed, so Windows SmartScreen warns about it. Click **More info**, then **Run anyway**. The warning is about the missing signature, not about a problem with the file.

## How to play

On first launch, create an account (an email and a password of at least 10 characters). Accounts and saves stay on your own computer.

| Key | Action |
|---|---|
| W / S (or Up / Down) | Walk forward and back, one tile per step |
| A / D | Sidestep |
| Q / E | Tap to turn 90 degrees, hold to turn smoothly (or look with the mouse) |
| Space or Enter | Attack, open doors and chests, use shrines and stairs |
| F | Class ability (6 mana) |
| 1 to 9 | Use the item in that slot |
| I | Inventory |
| M | Full map |
| Esc | Pause |

![Choose your hero](images/heroes.png)

- **Warrior:** strong and sturdy. Power Strike hits for double damage and stuns.
- **Mage:** fragile but powerful. Firebolt hits up to 4 tiles away and sets the target on fire.
- **Rogue:** fast, with many critical hits. Backstab hits for triple damage and poisons.

If you die on floor 2 or deeper, you can restart from floor 1 and keep your records, or start over everything.

![Floor 2 with the HUD and minimap](images/floor-2-hud.png)

## About

Made by Avazbek Akbaraliyev for the Object Oriented Programming 2 course at Inha University in Tashkent. The source code is in a private repository.
