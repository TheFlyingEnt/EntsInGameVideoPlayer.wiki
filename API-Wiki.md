# EntsVideoPlayer Mod – API Wiki
Welcome to the Ents In‑Game Video Player API documentation. This wiki explains:



* How to install and set-up EntsVideoPlayer
* How to call the API from another mod
* The Different types of URL


## Adding EntsVideoPlayer as a Dependency
```
dependencies {
  modImplementation files("../EntsVideoPlayerMod/build/libs/EntsVideoPlayerMod.jar")
}
```

## API Overview
The API exposes one main class:
```
public class EntsVideoAPI {
  public static void playCutscene(String path, boolean isURL);
  public static void playCutsceneFor(ServerPlayerEntity player, int type, String path);
}
```
</br>






# Playing a Cutscene (Client‑Side)
> ⚠️This only supports local or URL. @Depreciated <br>
> Does not work on **Multiplayer** and is **not recommended** to be used.
### Play local cutscene file
```
EntsVideoAPI.playCutscene("demo.mp4", false);
```
- This will look for a file in the config (config/entsvideoplayer)
- Play it immediately on the client


### Play remote video (URL)
```
EntsVideoAPI.playCutscene("https://example.com/cutscene.mp4", true);
```
> URL playback is streamed — it does not download the file to disk.
- This will play a file based from the URL
- Play it immediately on the client

</br>





# Playing a Cutscene for a Player (Multiplayer)
> Supports Local, URL or Texturepack
```
EntsVideoAPI.playCutsceneFor(
  ServerPlayerEntity player, 
  String source, 
  int type, 
  boolean disableMovement, 
  boolean hideHud
);
```


## Usage Case & Examples:
### Play local cutscene file
```
EntsVideoAPI.playCutsceneFor(player, "outro.mp4", 0, true, true);
```
- Look for a file in the config (config/entsvideoplayer)
- Play it immediately on the client
- *Please note: This requires the client to have the video. If not, it plays nothing*

### Play remote video (URL)
```
EntsVideoAPI.playCutsceneFor(player, "https://cdn.mysite/game_intro.mp4", 1, true, true);
```
> URL playback is streamed — it does not download the file to disk.

- Sends the client a custom networking packet
- Triggers the video UI to open
- Starts synchronized audio/video playback

### Play video via Texturepack
```
EntsVideoAPI.playCutsceneFor(player, "testvideoplayer:game_intro.mp4", 2, true, true);
```
> Video are located in texturepack
- Sends the client a custom networking packet
- Triggers the video UI to open
- Starts synchronized audio/video playback
- Video are located in texturepack

</br>

## The /playcutscene Command
### Syntax:
```
/playcutscene <player> <url|local|pack> <path>
```
### Usage Case & Example:
#### Play local file:
```
/playcutscene @p local intro.mp4
```
#### Play URL:
```
/playcutscene @p url https://cdn-useast1.kapwing.com/static/templates/rick-roll-video-meme-template-video-1da252ec.mp4
```

#### Play URL:
```
/playcutscene @p pack testpack:intro.mp4
```

<br>

## Full Example
```
//Shows video when Zombie dies
@Mixin(ZombieEntity.class)
public class ZombieDeathMixin {

  @Inject(method = "onDeath", at = @At("TAIL"))
  private void onDeath(DamageSource source, CallbackInfo ci) {
    if (source.getAttacker() instanceof ServerPlayerEntity player) {
      //Plays Video from URL
      EntsVideoAPI.playCutsceneFor(player, "https://example.com/zombie_death.mp4", 1, true);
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
      EntsVideoAPI.playCutsceneFor(player, "intro.mp4", 0, false);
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
- type (Int)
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




