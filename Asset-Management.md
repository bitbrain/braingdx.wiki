Asset Management has been taken to the next level in **braingdx**. On an average gamejam, developers do spend quite some time on setting up assets and accessing them via the [AssetManager](https://github.com/libgdx/libgdx/wiki/Managing-your-assets) in libgdx. However, this can introduce lots of boilerplate code, since you have to load all your assets in beforehand. This is where a so called `GameAssetLoader` comes into play:

```java
public class MyAssetLoader implements GameAssetLoader {

   @Override
   public void put(Map<String, Class<?>> map) {
      map.put("player.png", Texture.class);
   }
}
```
**braingdx** will automatically pick up the assets defined and load them for you. Make sure to provide your asset loader within the `BrainGdxGame` class:
```java
public class MyGame extends BrainGdxGame {

    @Override
    protected GameAssetLoader getAssetLoader() {
	return new MyAssetLoader();
    }

    /** rest of the class **/
}
```
## Automatic Asset Loading
The current approach allows us to automate things where needed. As a developer on a game jam I do not want to care about registering my assets. Ideally, the workflow should look like this:
1. move asset into `/assets` folder
2. define asset constant
3. use your asset straight away
This is possible with the so called [SmartAssetLoader](https://github.com/bitbrain/braingdx/blob/master/core/src/main/java/de/bitbrain/braingdx/assets/SmartAssetLoader.java) introduced in [0.1.0](https://github.com/bitbrain/braingdx/blob/master/CHANGELOG.md#version-010).

### Defining asset constants

Create a new interface called `Assets` which looks like this:
```java
public interface Assets {
   interface Textures {
      String PLAYER = "player.png";
   }
}
```
### Enabling smart asset loading

> this feature is not available for HTML projects!

After doing that you simply enable smart asset loading within your `BrainGdxGame` class:
```java
public class MyGame extends BrainGdxGame {

    @Override
    protected GameAssetLoader getAssetLoader() {
	return new SmartAssetLoader(Assets.class);
    }

    /** rest of the class **/
}
```
**braingdx** will automatically pick up your assets and load them respectively. **braingdx** knows how to translate assets into Java objects (e.g. [Texture](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/graphics/Texture.html), [Music](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Music.html), [Sound](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html), [TiledMap](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/maps/tiled/TiledMap.html)) by scanning the name of the sub-interface in your `Assets` interface.

### Smart Loading Configuration

The following configuration is provided by default:

| Interface Name|LibGdx Class |Notes
|----|----|----|
| Sounds | [Sound](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html) ||
| Musics | [Music](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Music.html) ||
| BitmapFonts | [BitmapFont](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/graphics/g2d/BitmapFont.html) ||
| Fonts | [FreeTypeFontGenerator](https://github.com/libgdx/libgdx/wiki/Gdx-freetype) |*depends on Freetype|
| Particles | [ParticleEffect](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/graphics/g2d/ParticleEffect.html) |
| TiledMaps | [TiledMap](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/maps/tiled/TiledMap.html) |

The configuration can be changed or extended by providing it on initialization:
```java
public class MyGame extends BrainGdxGame {

    @Override
    protected GameAssetLoader getAssetLoader() {
       SmartAssetLoaderConfiguration config = SmartAssetLoader.defaultConfiguration();
       config.getClassMapping.put("CustomType", Custom.class);
       // Make sure to register the loading of this new asset
       SharedAssetManager.getInstance().register(Custom.class, new CustomLoader(SharedAssetManager.fileHandleResolver));
	   return new SmartAssetLoader(Assets.class, config);
    }

    /** rest of the class **/
}
```
Doing that allows you to load custom asset types by defining them inside your `Assets` interface:
```java
public interface Assets {
   interface Textures {
      String PLAYER = "player.png";
   }
   interface CustomType {
      String CUSTOM_ASSET = "asset.custom";
   }
   /** more assets defined below **/
}
```
Read more on [this article how to register custom assets in libgdx](https://github.com/libgdx/libgdx/wiki/Managing-your-assets).
### Accessing smart loaded assets
In order to access an asset, simply do the following:
```java
AssetManager assetManager = SharedAssetManager.getInstance();
Texture playerTexture = assetManager.get(Assets.Textures.PLAYER, Texture.class);
```