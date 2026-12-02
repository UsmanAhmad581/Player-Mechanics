# Sphere Chaos: Power-Up Rumble

A fast, physics-based arena game built in **Unity 6** where you control a sphere on a floating platform and try to knock enemy spheres off the edge before they do the same to you. Collect power-ups, survive increasingly tough rounds, and take down the boss.

> Built as part of the Unity *Player Mechanics* learning path (Prototype 4 + Challenge 4), then extended with a main menu, controls screen, power-ups, boss round and bonus level.

---

## Screenshots

| Main Menu | Gameplay |
|:---:|:---:|
| ![Main Menu]<img width="1917" height="1007" alt="Screenshot 2026-12-01 181902" src="https://github.com/user-attachments/assets/4283cab9-47bd-4b19-a584-a4131bb67401" /> | ![Gameplay]<img width="1917" height="1078" alt="Screenshot 2026-12-01 181926" src="https://github.com/user-attachments/assets/ee84e7ad-5dcf-4f62-9624-d2a55bcd3d4f" /> |

| Round Start | Boss Round |
|:---:|:---:|
| ![Round 1]<img width="1917" height="1075" alt="Screenshot 2026-12-01 182004" src="https://github.com/user-attachments/assets/870c8fb7-7a1b-4af2-8c10-dd025a23c2a0" />| ![Boss Round]<img width="1916" height="1073" alt="Screenshot 2026-12-01 182033" src="https://github.com/user-attachments/assets/80d026a2-e63d-4f65-8118-ecafaf415d69" />|

| Game Over | Bonus Level |
|:---:|:---:|
| ![Game Over]<img width="1917" height="1077" alt="Screenshot 2026-12-01 182142" src="https://github.com/user-attachments/assets/de37aef9-866f-4242-9744-829a16a4caa7" />| ![Bonus Level]<img width="1917" height="1078" alt="Screenshot 2026-12-01 182156" src="https://github.com/user-attachments/assets/21c71b81-efa9-47c8-8876-4c386c32b508" />|

| Controls Screen |
|:---:|
| ![Controls]<img width="1913" height="1075" alt="Screenshot 2026-12-01 182218" src="https://github.com/user-attachments/assets/2bd99616-b09b-4f81-b728-6183b5a3fa93" />|


---

## Features

- **Physics-based combat**: push enemies off the platform using momentum and collisions.
- **Round system**: each round spawns more enemies; a **Boss Round** brings a giant enemy sphere.
- **Power-ups**:
  - 🔥 **Fire**: shoot homing rockets at enemies.
  - ⚡ **Bolt**: perform a ground *smash* that launches nearby enemies.
  - 💎 **Diamond**: automatic *pushback* shockwave that repels enemies.
- **Camera-relative movement** with a focal-point camera that rotates around the arena.
- **Full UI flow**: Main Menu → Game → Game Over (Retry / Quit), plus a Controls screen.
- **Bonus Level** (Challenge 4): a soccer-field stage with waves of soccer balls that speed up each wave, aiming at a goal.

---

## Controls

| Key | Action |
|-----|--------|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Rotate camera left / right |
| `F` | Fire rockets *(Fire power-up)* |
| `Space` | Smash ability *(Bolt power-up)* |
| Diamond pickup | Automatic pushback power |

---

## How to Play

1. Press **New Game** from the main menu.
2. Push enemy spheres off the platform. Don't fall off yourself!
3. Pick up power-ups that spawn on the platform and use them at the right moment.
4. Clear each round to advance. Survive to the **Boss Round**.
5. If you fall off, hit **Retry** or **Quit** on the Game Over screen.

**Bonus Level:** choose *Bonus Level* from the main menu to play the soccer-field challenge, where enemy speed increases with every wave.

---

## Scenes

| Scene | Description |
|-------|-------------|
| `Main Menu` | Title screen with New Game, Bonus Level, Controls, Quit |
| `Prototype 4` | Main arena game with rounds, power-ups and boss |
| `Challenge 4` | Bonus soccer-field level with waves |
| `Controls` | Control scheme and power-up reference |

---

## Getting Started

### Requirements

- **Unity 6** (`6000.5.8f1` or later in the 6000.x line)
- Windows, macOS or Linux

### Run the project

```bash
git clone <your-repo-url>
cd <your-project-folder>
```

1. Open **Unity Hub** → **Add** → select the project folder.
2. Open the project with Unity `6000.5.8f1`.
3. Open `Assets/Scenes/Main Menu`.
4. Press **Play**.

> Make sure all scenes are added in **File → Build Profiles → Scene List** so the menu buttons can load them.

### Build

1. **File → Build Profiles**
2. Choose your platform (Windows / Mac / Linux).
3. Click **Build** (or **Build And Run**).

---

## Project Structure

```
Assets/
├── Challenge 4/        # Bonus level (scripts, prefabs, instructions)
├── Course Library/     # Shared course assets (audio, materials, pickups, sky...)
├── Layer Lab/          # UI assets
└── Scenes/             # Main Menu, Controls, Prototype 4, ...
```

---

## Tech Stack

- **Engine:** Unity 6 (6000.5.8f1)
- **Language:** C#
- **Systems:** Rigidbody physics, Unity UI (Canvas / EventSystem), SceneManager, coroutines for power-up timers

---

## Roadmap

- [ ] Score and high-score tracking
- [ ] Sound effects and music polish
- [ ] Gamepad / mobile support
- [ ] More power-up types and enemy varieties
- [ ] Additional boss behaviours

---

## Credits

- Course assets and base project: **Unity Learn**
- Game design, scripting and UI: *Your Name*

## License

Add your license here (e.g. MIT). Note that Unity Learn course assets have their own usage terms.


https://github.com/user-attachments/assets/97bd1941-41b2-4ed1-9092-9f7ecbd8f579
Rocket Powerup

https://github.com/user-attachments/assets/fbf9720b-8e7a-4c0a-9cba-6769b87a80c0






