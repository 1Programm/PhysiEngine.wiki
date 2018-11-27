# - ObjectSpace -

The class ObjectSpace is basically just a list for GameObjects. <br>
They can be added to this list automatically.

<pre><code>[...]

/*
 * Creates a list for GameObjects and adds them automatically to it (if true is passed in)
 * As long as there is no new ObjectSpace created new GameObjects will automatically add themselves to this space
 * (You can still work around that)
 */
ObjectSpace space = new ObjectSpace(true);

/* 
 * Creates a loop on another thread, which will be updated 60 times per second
 */
FPSAnimator anim = new FPSAnimator(60);

/*
 * Tells the animator to automatically update and handle the objects in this space
 */
anim.setSpace(space);

[...]
</code></pre>