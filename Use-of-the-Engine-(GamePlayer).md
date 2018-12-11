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

There are some variables which will be used by the system (if they exist):

* "**GAME_FPS**" - The GamePlayer will look for an Integer with this name. If it doesn't exist the GamePlayer can't be started...
* "**GAME_BACKGROUND**" - It can be a Vector3 or a String. If it is set to a Vector3 the background will be displayed as a color with the values of the Vector3. If it is a String the GamePlayer will try to look for a image on the specified path in the String. This image will then be displayed in the background.

* "**WINDOW_NAME**" - The name for the window, which will be created
* "**WINDOW_SIZE**" - The Size for the window. It is stored as a Vector3.<br>
(If one or more of these 3 WINDOW - variables don't exist, the game will start without creating a window)

* "**GAME_GRAVITY**" - The gravity for the game. The System will look for a 

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(FPSAnimator)" class="previous">&laquo; FPSAnimator |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-engine-(ObjectSpace)" class="next">ObjectSpace &raquo;</a>