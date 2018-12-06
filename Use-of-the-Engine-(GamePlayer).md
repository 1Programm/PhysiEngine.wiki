<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(FPSAnimator)" class="previous">&laquo; FPSAnimator |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-engine-(ObjectSpace)" class="next">ObjectSpace &raquo;</a>

# GamePlayer

[(Go to the GamePlayer class)](https://github.com/1Programm/PhysiEngine/blob/master/PhysiEngine/src/com/github/physiengine/engine/GamePlayer.java)


The GamePlayer is the main Part of the Engine. 
One can use it to easily update GameObjects and handle events such as collision between them.

Otherwise one can create their own game - framework.


### GameStats

The GamePlayer takes in a parameter of the Class GameStats

The GameStats - class is a way to set up global Variables for your Game, which can be stored and loaded.

The GamePlayer will look for specific Variables in the GameStats to set up stuff.

The GameStats class passed into the GamePlayer constructor needs to have a „FPS“ Integer - Variable. It also needs „WINDOW_WIDTH“ and „WINDOW_HEIGHT“ to set up the Frame of the game.

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(FPSAnimator)" class="previous">&laquo; FPSAnimator |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-engine-(ObjectSpace)" class="next">ObjectSpace &raquo;</a>