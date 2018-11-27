### - FPSAnimator -

The FPSAnimator is designed to update something. <br>
It can be used to update a method or automate updating GameObjects

<pre><code>[...]

/* 
 * Creates a loop on another thread, which will be updated 60 times per second
 */
FPSAnimator anim = new FPSAnimator(60);

/*
 * You can pass in a method which will be called every time the anim is updated
 * You have to say if this method is the only thing the animator should update (true)
 * (More in the next chapter...)
 */
UpdateMethod update = () -> {
   //This will be called 60 times per second
};

anim.setUpdateMethod(update, false);




[...]
</code></pre>