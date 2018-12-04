<a href="https://github.com/1Programm/PhysiEngine/wiki/Introduction" class="previous">&laquo; Introduction |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GamePLayer)" class="next">GamePlayer &raquo;</a>

# - FPSAnimator -
[(To FPSAnimator class)](https://github.com/1Programm/PhysiEngine/blob/master/PhysiEngine/src/com/github/physiengine/engine/FPSAnimator.java)

The FPSAnimator is designed to update something. <br>
It can be used to update a method or automate updating GameObjects

<pre><code>[...]

/* 
 * Creates a loop on another thread, which will be updated 60 times per second
 */
FPSAnimator anim = new FPSAnimator(60);

/*
 * You can decide if you want to print out the Fps and updates by the animator
 */
anim.showFPS(true);

/*
 * You can pass in a method which will be called every time the anim is updated
 */
UpdateMethod update = () -> {
   //This will be called 60 times per second
};

anim.setUpdateMethod(update);

/*
 * To start the animator
 */
anim.start();

[...]
</code></pre>

<a href="https://github.com/1Programm/PhysiEngine/wiki/Introduction" class="previous">&laquo; Introduction |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GamePLayer)" class="next">GamePlayer &raquo;</a>