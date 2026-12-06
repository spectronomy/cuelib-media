# Commands

> This archived version is kept for old links. [Read the current guide](https://github.com/spectronomy/CueLib/blob/main/docs/commands.md).

All of them are under `/cuelib` and need permission level 2 (operators).

## Building a scene

| Command                                                  | Does                                                                              |
|----------------------------------------------------------|-----------------------------------------------------------------------------------|
| `marker <seat\|spot\|camera> <name> [settings]`          | Puts a marker where you stand, facing where you look. Settings as in [scenes](scenes.md). |
| `preview <camera>`                                       | Looks through the nearest `camera:<name>` marker, before anything is exported.    |
| `preview stop`                                           | Back to your own eyes.                                                            |
| `export <scene> <from> <to>`                             | Saves the box and its markers as a structure, any size.                           |
| `check <scene>`                                          | Lists the scene's places and cameras, or everything that's wrong with it.         |
| `reload <scene>`                                         | Reads the structure again. An open scene gets rebuilt with everyone in it.         |

## Trying it out

| Command                                                   | Does                                                                          |
|-----------------------------------------------------------|-------------------------------------------------------------------------------|
| `open <scene>`                                            | Opens a scene with nobody in it.                                              |
| `join <scene> [players] [place]`                          | Puts players in (the first free places, or the given one).                    |
| `leave [players]`                                         | Takes them back to where they were.                                           |
| `close <scene>`                                           | Everyone leaves, and the scene is gone.                                       |
| `list`                                                    | The open scenes and who's where.                                              |
| `camera <scene> <camera> [cut\|blend\|fade [ticks]]`      | The shared shot.                                                              |
| `view <players> <camera> [cut\|blend\|fade [ticks]]`      | A shot of their own.                                                          |
| `view <players> shared [...]`                             | Back to the shared shot.                                                      |
| `act <players> <none\|wave\|lie\|reset> [item]`           | What those players do. `reset` goes back to what their place does.            |
| `act place <scene> <place> <none\|wave\|lie> [item]`      | What a place does.                                                            |
| `mannequin <scene> <place> <skin>`                        | A mannequin at a place while it's free.                                       |
| `mannequin <scene> <place> remove`                        | Takes it away.                                                                |
| `time <scene> <ticks\|day\|noon\|sunset\|night\|midnight\|sunrise\|world>` | The scene's time of day.                                   |
| `weather <scene> <clear\|rain\|snow\|thunder\|world>`     | The scene's weather.                                                          |
| `music <scene> <sound> [volume]` / `music <scene> stop`  | The scene's music.                                                            |
| `play <cutscene> [players]`                               | Plays a [cutscene](cutscenes.md).                                             |

`[players]` is a normal target, like in `/tp`: one name or a selector such as `@a` or `@a[distance=..10]`. Several
names in a row don't work, use a selector instead. Without it, the command applies to whoever runs it.
