# Pumpkin Knight

A 2D side-scrolling platformer built in Unity with C#. You play a pumpkin-headed
knight through three levels, fighting enemies with a melee attack and reaching
the exit with health to spare.

A gameplay recording, `Pumpkin Knight Demo.mp4`, is included in the repository.

## Requirements

- **Unity 6000.4.2f1** — the version the project was built against
- **Git LFS** — required before cloning

Art, audio and the demo video are stored in Git LFS. Without it you will clone
pointer files instead of real assets and the project will open with everything
missing:

```bash
git lfs install
git clone https://github.com/Charlie-Martinez/pumpkin-knight.git
```

Open the folder in Unity Hub and load `Assets/MainMenu.unity` to start.

## Scenes

| Scene | Purpose |
|---|---|
| `MainMenu.unity` | Title screen with the start button |
| `Scenes/Start.unity` | Opening scene |
| `Scenes/Level1–3.unity` | The three playable levels |
| `Scenes/Finish.unity` | End screen |

## Scripts

All gameplay code is in `Assets/_Scripts`:

| Script | Role |
|---|---|
| `PlayerMovement.cs` | Movement, jumping with a grounded check and cooldown, a timed melee attack hitbox, and player health |
| `Enemy.cs` | Chases the player inside a set range, attacks on a cooldown, takes damage and plays a death state |
| `HealthBar.cs` | Drives a UI fill image from the player's current health |
| `Checkpoint.cs` | Trigger volume that updates the player's respawn point |
| `LevelExit.cs` | Trigger volume that loads the next scene by build index |
| `CameraFollow.cs` | Smoothed follow camera, clamped to level bounds |
| `Background.cs` | Background sprite setup |
| `StartButton.cs` | Loads Level 1 from the menu |

Built on the Universal Render Pipeline (2D), Unity's Input System, and
TextMesh Pro.

## Credits

Built for a game design course. The gameplay code, scene construction and level
design are mine.

Audio comes from two third-party packs included under `Assets/Audio/Music`:

- **JDSherbert** — Minigame Music Pack
- **HorrorSFX** — ambient and effect library

## Notes

Things I would change with more time:

- Enemy behaviour is a single chase-and-attack state machine; patrol routes and
  varied enemy types would make the levels less repetitive
- `LevelExit` loads scenes by build index, which breaks if the build order
  changes — scene names would be safer
- Audio ships as uncompressed WAV, and ten tracks are duplicated as M4A, which
  is most of the repository's size
- No save system; progress resets when you quit
