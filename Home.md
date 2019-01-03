Too lazy to learn how to make animations in Unity and use the Animator? For shame!

Then again, ain't nobody got time for that! [Custom Animation Array](https://github.com/LIONisaQT/unity-animation-array/blob/master/Assets/Scripts/CustomAnimationArray.cs) allows you to add sprites for your animation, as well as do other things required for animations all from the comfort of your Inspector. Unfortunately this will not play nicely with most objects in the 2D Game Kit, meaning if you use this component, don't expect it to interact well (if at all!) with 2D Game Kit assets. At the very least, they're compatible with the tile map provided you use the correct layers so that's good at least.

## How to Use
Add the Custom Animation Array script to the object you wish to animation. If there already isn't a Sprite Renderer for the object, the script will automatically add one.

### Important note on animation order
You should note that there is currently no way to edit the hierarchy of animations. The current implementation looks down the array of animations and whatever's last is the final execution, meaning if your array is ordered like this:

1. Idle (no trigger)
2. Run (x-axis movement trigger)
3. Jump (y-axis movement trigger)

And you are moving right and down, the execution looks like this:

1. Replace current animation with running animation (because you are moving along the x-axis).
2. Replace current animation with jumping animation (because you are moving along the y-axis).

Final result: jump animation

In this situation, this is the intended result because you don't want to show the character's running animation in the air if they have some sort of airborne animation, but imagine if you swapped the order of the running and jumping animations. Your character would first go through their jump animation, and then immediately have it swapped out with their running animation.

## Wishlist/To-Do List
More robust function calling. Right now there is the groundwork for functions to be called on start and finish of the animation, but nothing for specific keyframes. I need to add more places to invoke functions on specific frames, which should be easy enough (each CustomAnimation element should have a function list attached to it).

Animation `mustComplete` check. I also want a check for making sure an animation completes before going into the next animation. Whether or not it should buffer is up to me (I'm probably too lazy to implement some sort of buffering), but having a `mustComplete` check is important imo.

Dynamic rearrangement. A custom inspector element to rearrange the array of animations in the inspector. As mentioned earlier, the animation array implementation is almost stack-like, where the last animation created will have a higher priority for animation.

There's also some small fixes here and there that I should consider, such as when an animation has a null image and such, but those are low priority.