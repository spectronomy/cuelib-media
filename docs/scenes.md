# Scenes and markers

> This archived version is kept for old links. [Read the current guide](https://github.com/spectronomy/CueLib/blob/main/docs/scenes.md).

A scene is a structure file with markers in it. The markers are entities (armor stands, usually) with a name that
says what they are. CueLib reads them, takes them out, and builds the rest.

## Where scene files live

- In a mod or datapack: `data/<namespace>/structure/<path>.nbt` (`structures/` on Minecraft 1.20.1).
- In the world: `<world>/generated/<namespace>/structures/<path>.nbt`. This is where `/cuelib export` and structure
  blocks save. A file in the world wins over one with the same id in a mod.

One file can serve several Minecraft versions if you save it in the oldest one: newer versions upgrade it as they load
it, while an older version turns every block it doesn't know into air.

`Cue.open(server, id)` builds the scene in the `cuelib:stage` dimension, in its own slot 1024 blocks from any other.
The scene only gets built again when the structure changes.

## Markers

| Name                 | What it is                                                                          |
|----------------------|-------------------------------------------------------------------------------------|
| `seat:<name>`        | A player sits here. Put the marker on top of the block they sit on.                 |
| `spot:<name>`        | A player stands here. The marker stands where their feet go.                        |
| `camera:<name>`      | A camera. The lens is at the marker's eye height, so stand where your eyes should be. |

Names can use letters, digits, `_`, `.` and `-`. Places are handed out in name order, and the order counts the way
people do, so `2` comes before `10`. The camera called `main` (or else the first one) is the one a scene opens with.

The marker's rotation is the direction the place or camera faces. The armor stand's head tilt is the pitch.
`/cuelib marker` sets both from where you look.

### Settings

You can add settings after the name, separated by spaces:

| Setting                | On             | Does                                                                          |
|------------------------|----------------|-------------------------------------------------------------------------------|
| `pitch=<degrees>`      | all            | Overrides the head tilt. Positive looks down.                                 |
| `fov=<degrees>`        | camera         | The field of view, from 1 to 170. Without it, the player's own setting.       |
| `roll=<degrees>`       | camera         | Tilts the picture.                                                            |
| `act=wave\|lie\|none`  | seat, spot     | What whoever is here does (see below).                                        |
| `hold=<item id>`       | seat, spot     | An item in their main hand, only for show: `hold=minecraft:cake`.             |
| `skin=<player name>`   | seat, spot     | A mannequin with this skin sits here while no player is in the place.         |

For example: `camera:close fov=40 roll=5`, `seat:host act=wave`, `seat:3 hold=minecraft:cake skin=Notch`.

A typo is reported straight away. `/cuelib marker` refuses the name, and `/cuelib check` and `Cue.open` list every
problem in the scene at once.

## Acts, time, weather and music

These are drawn on the client, so players need CueLib on their side to see them. The world itself doesn't change.

- **Acts.** `wave` raises the right arm and waves it. `lie` lays the player on their back, on the ground at a spot or on top of a
  seat. `hold` puts an item in
  their hand. A place's act applies to whoever is there, mannequins included. `CueScene.act(player, act)` sets an
  act for one player, on top of what their place does.
- **Time.** `CueScene.time(ticks)` takes 0 to 24000, like `/time set`, and sets the sun, the stars and the light.
  `-1` brings back the world's own time.
- **Weather.** `CueScene.weather(Weather.RAIN)` takes `CLEAR`, `RAIN`, `SNOW` or `THUNDER`, and `null` brings back
  the world's own. Rain eases in and out over a couple of seconds. Nothing gets wet, no snow piles up, and no
  lightning strikes.
- **Music.** `CueScene.music(soundId, volume)` plays a track in place of the game's music, on the music slider. It
  fades in and out over two seconds, players who join later hear it too, and `null` fades it out. Players hear it
  until they leave.

## Mannequins

A mannequin is a stand-in player with someone's skin, sitting or standing at a free place. When a real player takes
the place, the mannequin goes away, and it comes back when they leave. It only exists in packets: the server has no
entity to tick or save, and vanilla clients see it too. It has no nametag.

Give a place one with `skin=<name>` on its marker, or at runtime with `CueScene.mannequin(place, "Notch")`. Pass
`null` to remove it. The skin is fetched once, the same way player heads get theirs. If it can't be found, the
mannequin gets a default skin, and the server log says so.

## A scene that's already in the world

For a village or a boss arena, there's nothing to build. Describe the scene in code and open it on the spot:

```java
SceneDef def = SceneDef.builder(id)
        .spot("hero", new Vec3(0.5, 0, 0.5), 180, 0)
        .place(new SceneDef.Place("king", new Vec3(4.5, 1, 0.5), 90, 0, true, Act.NONE, "Notch"))
        .camera("main", CamPose.of(new Vec3(0.5, 2, 6), 180, 10))
        .build();
CueScene s = Cue.openAt(level, arenaCorner, def);
```

## Changing a scene

Export again, then run `/cuelib reload <scene>`. If the scene is open, it gets rebuilt in a new slot, and everyone in
it moves over to the same place. The time, weather and acts set from code carry over, and a running cutscene
stops. A broken file leaves the open scene as it was and lists what's wrong.
