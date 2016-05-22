# Why braingdx?

The existing [libgdx project](https://libgdx.badlogicgames.com) comes with great functionality and utilities. However, during different game jams I noticed that I always had to write the same "boilerplate" code over and over. Plugging together several components and setting up a rendering pipeline with object pooling, tweening and shaders. As a result I put all these utilities in an own Gradle project which inherited from libgdx and called it *braingdx*. This library was born and I am proud to share with you my utility collection to write more awesome games in Java!

# Setting up

**First of all you need an existing libgdx project!** 
After your game project has been created, modify the build.gradle and add the respective braingdx dependency to the core project:
```gradle
compile braingdx:com.github.myrealitycoding:{version}
```
After you added the dependency, change the following line in Game class from:
```java
public class MyGameClass implements ApplicationListener {
   /* the rest of your code */
}
```
to
```java
public class MyGameClass extends BrainGdxGame {
   /* the rest of your code */
}
```
Now your game runs with braingdx. Feel free to use the whole toolkit. Which power does the `BrainGdxGame` class have? Find it out on the game section.