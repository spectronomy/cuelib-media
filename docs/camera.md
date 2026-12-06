# Camera

> This archived version is kept for old links. [Read the current guide](https://github.com/spectronomy/CueLib/blob/main/docs/camera.md).

## Shots

A `Shot` is what the camera does. All the poses are in world coordinates. `scene.cameraPose("main")` gives one of
the scene's cameras.

```java
Shot.still(pose)                                   // holds still
Shot.move(a, b, 200, Ease.SMOOTH)                  // from a to b in 200 ticks
Shot.path(List.of(a, b, c, d), 400, Ease.SMOOTH)   // a smooth curve through every pose
shot.thereAndBack()                                // back and forth, forever (a drift behind a menu)
shot.lookingAt(player)                             // turns to keep their eyes in the middle
shot.lookingAt(new Vec3(...))                      // or a point
shot.following(boat)                               // the poses become offsets from the boat's feet
shot.shaking(0.5)                                  // a slow hand-held drift, in degrees (0.3 to 1 looks right)
```

The shake follows the player's "Screen Effects" setting, so at 0% the camera holds still.

A path gives each stretch time by its length, and by how far the camera turns along it. Field of view and roll
change smoothly along the path too.

`Ease` is `LINEAR`, `SMOOTH` (almost always the one you want), `IN` or `OUT`.

## Transitions

`Transition.CUT` jumps. `Transition.blend(ticks)` glides the camera over from wherever it is. `Transition.fade(ticks)`
goes through black and switches at the darkest moment.

## Who sees what

- `scene.show(shot, t)` and `scene.camera(name, t)` set the shared shot. Players who join later get it too, already
  running for the right number of ticks.
- `scene.show(player, shot, t)` and `scene.camera(player, name, t)` give one player a shot of their own, for example a
  close-up on their seat when it's their turn. It stays theirs until `scene.showShared(player, t)`.
- `scene.fade(1, 20)` fades everyone's picture to black, and `scene.fade(0, 20)` fades it back. The shot keeps going
  underneath.

## Look

`CueLook(self, chat, bars)`:

- `self`: the player sees their own body in the shot, with their name over it.
- `chat`: chat messages still pop up.
- `bars`: black cinema bars at the top and bottom.

`CueLook.SCENE` (self and chat) is for lobbies. `CueLook.FILM` (bars only) is for cutscenes.

While the cue camera is on, the HUD, the hand and the block outline are hidden. The player can't move, turn or
click, but chat and the pause menu still work. Toasts (advancements, recipes) wait and show up afterwards, and the
HUD fades back in over half a second once the camera lets go (from 1.21.2 the game can't tint the whole HUD, so
there it comes back at once, halfway through that half second).

## Client only

A mod without a server part can drive the camera directly:

```java
CueCamera.play(shot, Transition.fade(30), CueLook.FILM);
CueCamera.subtitle(Component.literal("..."), 80);
CueCamera.fade(1, 20);
CueCamera.music(SoundEvents.MUSIC_MENU.value(), 0.8f);   // the game's music stays quiet while it plays
CueCamera.skippable(() -> myCutscene.skip());     // "hold space to skip", then runs this
CueCamera.stop(Transition.blend(40));   // glides back into the player's eyes
CueCamera.music(null, 0);                // fades the music out
```

`skippable(null)` takes the hint away again. The skip is only offered while the cue camera is on.

`CueCamera` keeps its own clock, so the shot stops while the game is paused.
