Animations [are already supported](https://github.com/libgdx/libgdx/wiki/2D-Animation) by **libgdx** natively. However, this implementation is too generic to fit into the **braingdx** framework. Instead, **braingdx** implements its own *Animation Utility* which is easy to use. Imagine the following spritesheet:

![SpriteSheet](https://github.com/bitbrain/braingdx/raw/master/demo/assets/rpg/character-tiles.png)

As you can see the sprite sheet contains 8 different characters in total, each of them has 4 different animations for each direction. This is how you can animate the second character from the top left in **braingdx**:
```java
/* in your AbstractScreen implementation */
// get the tileset as a texture, alternatively load it directly with libgdx
// The ID of your character
final int RPG_CHARACTER_ID = 1;
Texture texture = SharedAssetManager.getInstance().get(Assets.RPG.CHARACTER_TILESET);
// Convert the texture into a sprite sheet and describe how many tiles exist
SpriteSheet sheet = new SpriteSheet(texture, 12, 8);
// Describe how GameObjects of type 'RPG_CHARACTER_ID' should be rendered
getRenderManager().register(RPG_CHARACTER_ID, new AnimationRenderer(
	   new SpriteSheetAnimation(sheet)
	      .offset(3, 0) // 4th tile from the left (3=index)
	      .interval(0.2f) // change frame every 200ms
	      .direction(Direction.HORIZONTAL) // Animate directional
	      .type(AnimationTypes.FORWARD_YOYO) // Animate to the end and then backwards and repeat
	      .frames(3) // the animation of the character has only 3 frames in total
	));
```
The result will be a moving character which walks down without moving.