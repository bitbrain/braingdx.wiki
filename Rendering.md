A `Renderer` describes how a game object should get rendered:

```java
public class MyRenderer implements GameObjectRenderer {
    @Override
    public void init() {
        // is called when the renderer gets attached
    }

    @Override
    public void render(GameObject object, Batch batch, float delta) {
        // is called when the object should get rendered
    }
}
```
brainGDX already comes with various predefined renderers which you can use to describe the render behavior for your entities:
* [SpriteRenderer](https://bitbrain.github.io/braingdx/docs/latest/de/bitbrain/braingdx/graphics/renderer/SpriteRenderer.html) renders a defined sprite.
* [AnimationRenderer](https://bitbrain.github.io/braingdx/docs/latest/de/bitbrain/braingdx/graphics/animation/AnimationRenderer.html) renders a defined animation.

## Registering a renderer

We need to register a renderer in order to display game objects on the screen:
```java
// Retrieve the renderManager instance
RenderManager renderManager = context.getRenderManager();
// Registering a new renderer for game objects of type '1'
renderManager.register(1, new SpriteRenderer(Assets.Textures.PLAYER));
```
When running again you should see a red square on the screen. 

To learn how to use the renderers, especially how to add actual game objects to your game [learn more about game worlds](https://github.com/bitbrain/braingdx/wiki/game-world). Also [learn more about the game camera](https://github.com/bitbrain/braingdx/wiki/game-camera) and how to track player movement.