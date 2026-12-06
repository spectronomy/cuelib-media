# Lobbies

> This archived version is kept for old links. [Read the current guide](https://github.com/spectronomy/CueLib/blob/main/docs/lobby.md).

A lobby is a scene where players sit while they wait, with a menu over it. Here's how the pieces fit.

## Server

```java
CueScene lobby = Cue.open(server, ResourceLocation.fromNamespaceAndPath("mymod", "lobby"));
lobby.join(player);                                  // the first free seat
lobby.camera(player, "close_" + lobby.placeOf(player), Transition.blend(30)); // their own close-up for a moment
lobby.show(Shot.path(List.of(lobby.cameraPose("a"), lobby.cameraPose("b"), lobby.cameraPose("c")), 600, Ease.SMOOTH)
        .thereAndBack(), Transition.fade(30));       // a slow drift for everyone else
lobby.time(13000);                                   // evening, whatever time it is in the world
lobby.act(host, Act.wave());

CueEvents.onJoined((s, p) -> { /* tell the others, update the menu */ });
CueEvents.onClosed(s -> { /* everyone is back where they were: start the game */ });
```

Use mannequins (`skin=<name>` on a seat marker, or `lobby.mannequin("4", "Notch")`) so that a lobby with one player
in it still looks full.

## Client: the menu

A normal `Screen` blurs the world and pauses single player. `CueScreen` does neither, so the scene keeps moving
behind the menu:

```java
public class LobbyScreen extends CueScreen {
    public LobbyScreen() { super(Component.literal("lobby")); }

    @Override
    protected void init() {
        addRenderableWidget(Button.builder(Component.literal("Ready"), b -> sendReady())
                .bounds(width / 2 - 50, height - 40, 100, 20).build());
    }

    @Override
    public void render(GuiGraphics g, int mouseX, int mouseY, float partialTick) {
        super.render(g, mouseX, mouseY, partialTick);
        g.drawCenteredString(font, "waiting for players (2/4)", width / 2, 20, 0xFFFFFF);
    }

    @Override
    public boolean shouldCloseOnEsc() { return false; } // a lobby that doesn't let go
}
```

Open it when the player joins (from your own packet, or from `CueCamera.active()` turning on). The camera, bars and
subtitles are drawn under any screen, so your menu always sits on top.
