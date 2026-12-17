# zero_trace

A 2D stealth game made in Unity. Steal the museum's loot and reach the exit without being caught by guards, cameras, dogs or the police.

The focus is on enemy AI: each type of enemy senses, remembers and searches for the player in its own way.

## How to play

Collect at least one piece of loot, then get to the exit. Two areas are locked, and each needs its own keycard.

| Key | Action |
| --- | --- |
| `WASD` or arrow keys | Move |
| `Shift` | Run: faster, but louder and leaves a stronger scent |
| `Ctrl` or `C` | Crouch: slow and silent, with a faint scent |
| `E` | Hide, or leave a hiding spot |
| `F` | Knock over an object to distract guards |
| `B` | Buy a dog treat with $50 of loot |
| `T` | Use the treat on a nearby dog |
| `R` | Restart |

## Enemy AI

| Enemy | How it works |
| --- | --- |
| **Guards** | Patrol, investigate, chase and search. They share sightings with nearby guards. |
| **Dogs** | Track the player by sight, sound and scent. |
| **Police** | Arrive after an alarm, share the player's last known position and split up to search. |
| **Cameras and lasers** | Sweep or switch on and off, and alert the nearest guards. |

### How the dogs decide what to do

On each frame, a dog acts on the strongest clue it has:

```mermaid
flowchart LR
    A[Sees the player?] -- yes --> B[Chase]
    A -- no --> C[Heard something recently?]
    C -- yes --> D[Investigate the sound]
    C -- no --> E[Strong scent nearby?]
    E -- yes --> F[Follow the scent]
    E -- no --> G[Patrol]
```

- **Sight:** a vision cone with line-of-sight checks, so walls block the view.
- **Sound:** running carries further than walking, and crouching is silent. Walls block sound.
- **Scent:** the player leaves a trail that fades over 15 seconds. Running leaves the strongest scent and crouching the weakest.
- **Pathfinding:** A* on the museum grid, updated as the target moves.
- **Dog treats:** a treat distracts a nearby dog for five seconds.

## Run it

1. Install **Unity 2021.3.14f1** with Unity Hub.
2. Clone the repository and open the folder in Unity Hub:
   ```bash
   git clone https://github.com/Anushree19S/zero_trace-.git
   ```
3. Open `Assets/Scenes/Test_Pratiksha.unity`, which includes the guards, dogs and police.
4. Add the scene in **File > Build Settings**, so that restarting with `R` works.
5. Press **Play**.

## Project structure

```
Assets/
  Maps/               Museum layouts as text files
  Scenes/             Unity scenes
  Scripts/
    DOG/              Dog perception, scent tracking, pathfinding and behaviour
    cops/             Police behaviour, squad coordination and pathfinding
    GuardAI.cs        Guard behaviour
    MuseumBuilder.cs  Builds the level from a map file
    GameManager.cs    Loot, keycards, dog treats, and winning or losing
```

The level is built from a plain text map, where each character is one tile. For example, `#` is a wall, `G` a guard, `D` a dog and `$` loot.

## Team

| Contributor | Main work |
| --- | --- |
| **Anushree** ([Anushree19S](https://github.com/Anushree19S)) | Dog AI (sight, sound, scent and A* pathfinding), dog treats, project setup |
| **VrajS** | Guard AI, player controls, cameras, lasers, doors, level builder |
| **Pratikshawarake** | Police AI and squad search, museum decoration, level builder |

Built with Unity and C#.
