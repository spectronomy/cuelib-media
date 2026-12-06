# Cutscenes

> This archived version is kept for old links. [Read the current guide](https://github.com/spectronomy/CueLib/blob/main/docs/cutscenes.md).

A cutscene is a JSON file in a mod or datapack, at `data/<namespace>/cuelib/cutscene/<path>.json`. It's read fresh
every time it plays, so after `/reload` the edited file is the one that runs.

```json
{
  "scene": "cuelib:example_campfire",
  "look": {"self": true, "chat": false, "bars": true},
  "time": "sunset",
  "end": "stay",
  "steps": [
    {"camera": "wide"},
    {"subtitle": {"text": "the fire was still warm", "italic": true}, "ticks": 80, "wait": 30},
    {"path": ["wide", "side", "main"], "ticks": 160, "look_at": "place:1", "wait": 60},
    {"sound": "minecraft:block.note_block.chime", "pitch": 0.8},
    {"act": "wave", "place": "2"},
    {"subtitle": "someone waved from across the fire", "ticks": 70, "wait": 110},
    {"look": "scene"},
    {"camera": "main", "transition": "blend", "ticks": 40}
  ]
}
```

Play it with `/cuelib play <cutscene> [players]` or `Cue.play(server, id, players)`. Both open the scene, put the
players in it and start. `CueScene.play(id)` runs it in a scene that's already open, with whoever is there.

Before anything runs, every camera and place name is checked against the scene. A broken file runs nothing, and
the error lists every problem with its step number.

## Top level

| Key         | Default   | Meaning                                                                          |
|-------------|-----------|----------------------------------------------------------------------------------|
| `scene`     | none      | The scene to open. Only `Cue.play` and `/cuelib play` need it.                    |
| `steps`     | required  | The list below.                                                                  |
| `skippable` | `true`    | Players can hold jump to skip.                                                   |
| `end`       | `"close"` | `close`: everyone goes back once it's over. `stay`: they stay in the scene.      |
| `look`      | none      | Same as a `look` step at the start.                                              |
| `time`      | none      | Same as a `time` step at the start.                                              |
| `weather`   | none      | Same as a `weather` step at the start.                                           |

## Steps

Steps run one after another. Each step waits as long as it takes (a path waits for its `ticks`, for example). Add
`"wait": <ticks>` to any step to change that: `"wait": 0` lets the next step start at the same moment.

| Step                                                      | Does                                                                                                    |
|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `{"camera": "main"}`                                      | Cuts to a camera. Add `"transition": "blend"` or `"fade"`, with `"ticks"` for its length.               |
| `{"path": ["a", "b", "c"], "ticks": 200}`                 | Moves through the cameras. Also takes `"ease"`, `"there_and_back": true` and `"transition"`.            |
| `"look_at"` / `"follow"`                                  | On a camera or path step: `"place:<name>"` (whoever is there, mannequins too) or `[x, y, z]` from the scene's corner. |
| `"shake": 0.5`                                            | On a camera or path step: a slow hand-held drift, in degrees.                                           |
| `{"wait": 40}`                                            | Just waits.                                                                                             |
| `{"subtitle": "text", "ticks": 60}`                       | A line at the bottom. Takes a plain string or a text component like `{"translate": "..."}`.             |
| `{"sound": "minecraft:...", "volume": 1, "pitch": 1}`     | A sound with no position, like a voice over.                                                            |
| `{"music": "minecraft:...", "volume": 1}`                 | Music in place of the game's own. It fades in, keeps going after the cutscene, and `null` fades it out. |
| `{"act": "wave", "place": "2", "hold": "minecraft:cake"}` | Sets what a place does. Without `"place"` it sets every place.                                         |
| `{"mannequin": "Notch", "place": "3"}`                    | Puts a mannequin at a place. `null` takes it away.                                                      |
| `{"time": "night"}`                                       | Ticks, or `day`, `noon`, `sunset`, `night`, `midnight`, `sunrise`, or `world` for the world's own time. |
| `{"weather": "rain"}`                                     | `clear`, `rain`, `snow`, `thunder`, or `world`.                                                         |
| `{"look": "film"}`                                        | `scene`, `film`, or `{"self": true, "chat": false, "bars": true}`. `film` hides the player's own body, so when the players are part of the shot, use the last one. |
| `{"fade": 1, "ticks": 20}`                                | Fades to black (1) or back (0).                                                                         |
| `{"command": "give @a cake", "as": "players"}`            | Runs a command, as the server at the scene's corner (`"server"`, the default) or as each player.        |

## Skipping

While a skippable cutscene runs, players with CueLib see "hold space to skip" in the corner. Once everyone who can
skip has held it, the picture goes black. The rest of the steps then run in one go: cameras cut straight to where
they end, commands, acts, time and weather still happen, and subtitles, sounds and waits are left out. Then the
picture comes back.

`CueEvents.onCutsceneEnded((scene, id) -> ...)` fires for every way a cutscene can end: played through, skipped,
replaced by another, or its scene closed.
