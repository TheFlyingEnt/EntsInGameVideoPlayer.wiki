# EntsVideoPlayer Mod – API Wiki
Welcome to the Ents In‑Game Video Player API documentation. This wiki explains:

* How to install and set up the mod
* How to call the API from another mod
* How to play local and remote (URL‑based) videos
* How to use commands
* How to register custom cutscenes
* Full code examples

## Adding EntsVideoPlayer as a Dependency
```
dependencies {
  modImplementation files("../EntsVideoPlayerMod/build/libs/EntsVideoPlayerMod.jar")
}
```


## Adding EntsVideoPlayer as a Dependency
The API exposes one main class:
```
public class EntsVideoAPI {
  public static void playCutscene(String path, boolean isURL);
  public static void playCutsceneFor(ServerPlayerEntity player, String path, boolean isURL);
}
```
</br>

## Playing a Cutscene (Client‑Side)
### Play local cutscene file
```
EntsVideoAPI.playCutscene("demo.mp4", false);
```
This will:
- Look for a file in the config (config/entsvideoplayer)
- Play it immediately on the client

### Play remote video (URL)
```
EntsVideoAPI.playCutscene("https://example.com/cutscene.mp4", true);
```
> URL playback is streamed — it does not download the file to disk.

</br>

## Playing a Cutscene for a Player (Multiplayer)
### Play local cutscene file
```
EntsVideoAPI.playCutsceneFor(player, "outro.mp4", false);
```
This will:
- Look for a file in the config (config/entsvideoplayer)
- Play it immediately on the client
- Please note: This requires the client to have the video. If not, it plays nothing

### Play remote video (URL)
```
EntsVideoAPI.playCutsceneFor(player, "https://cdn.mysite/game_intro.mp4", true);
```
> URL playback is streamed — it does not download the file to disk.

This automatically:
- Sends the client a custom networking packet
- Triggers the video UI to open
- Starts synchronized audio/video playback

## File Placement for Local Videos
Local videos should be placed in:
```
config/entsvideoplayer
```
Example:
```
config/entsvideoplayer/intro.mp4
```
Then referenced as:
```
EntsVideoAPI.playCutscene("entsvideoplayer:intro.mp4", false);
```

## The /playcutscene Command
### Syntax
```
/playcutscene <player> <url|local> <path>
```
### Examples
Play local file:
```
/playcutscene @p local intro.mp4
```
Play URL:
```
/playcutscene @p url https://cdn-useast1.kapwing.com/static/templates/rick-roll-video-meme-template-video-1da252ec.mp4
```

## Full Example
```
//Shows video when Zombie dies
@Mixin(ZombieEntity.class)
public class ZombieDeathMixin {

  @Inject(method = "onDeath", at = @At("TAIL"))
  private void onDeath(DamageSource source, CallbackInfo ci) {
    if (source.getAttacker() instanceof ServerPlayerEntity player) {
      //Plays Video from URL
      EntsVideoAPI.playCutsceneFor(player, "https://example.com/zombie_death.mp4", true);
    }
  }
}

```
## Full Example Mod Using the API
```
//Shows video when player joins world
public class MyMod implements ModInitializer {
  @Override
  public void onInitialize() {
    ServerPlayConnectionEvents.JOIN.register((handler, sender, server) -> {
      ServerPlayerEntity player = handler.player;

      //Plays Video from config
      EntsVideoAPI.playCutsceneFor(player, "intro.mp4", false);
    });
  }
}
```

## Networking Summary
The mod uses a payload:
``
entsvideoplayer:play_cutscene
``
with fields:
- source (String)
- isURL (Boolean)
- disableMovement (boolean)
- hideHud (boolean)

## Future API Expansion
Planned features:
- Preloading video chunks
- Customizable overlays (text, images)
- Event hooks (onFinished, onStart)
- Server‑side video playlists

## Contact / Issues
Please open an issue on GitHub:
``
https://github.com/TheFlyingEnt/EntsInGameVideoPlayer/issues
``
