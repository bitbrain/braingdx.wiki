This framework fully integrates with [box2d](https://box2d.org/) and [box2dlights](https://github.com/libgdx/box2dlights):
![physics](https://github.com/bitbrain/braingdx/blob/master/physics.gif)

## Using the PhysicsManager

Simply access the [PhysicsManager](https://bitbrain.github.io/braingdx/docs/latest/de/bitbrain/braingdx/physics/PhysicsManager.html) via the `GameContext`:
```java
GameWorld gameWorld = context.getGameWorld();
GameObject gameObject = gameWorld.newGameObject();

PhysicsManager physicsManager = context.getPhysicsManager();
BodyDef bodyDef = new BodyDef(/* create body def here */);
FixtureDef fixtureDef = new FixtureDef(/* create FixtureDef here */);

physicsManager.attachBody(bodyDef, fixtureDef, gameObject);
```
First of all, we create a new game object. Afterwards we are defining a **BodyDef** and **FixtureDef** which describes the shape of the physics object as well as its physical properties. Then we simply attach it to the game object. At runtime, **braingdx** keeps care of updating the `GameObject` respectively.
