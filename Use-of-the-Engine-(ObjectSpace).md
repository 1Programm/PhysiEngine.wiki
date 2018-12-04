<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GamePlayer)" class="previous">&laquo; GamePlayer |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(Tag-System)" class="next">Tag-System &raquo;</a>

# - ObjectSpace -

[(To ObjectSpace class)](https://github.com/1Programm/PhysiEngine/blob/master/PhysiEngine/src/com/github/physiengine/engine/ObjectSpace.java)

The class ObjectSpace is basically just a list for GameObjects. <br>
They can be added to this list automatically.


### Use the ObjectSpace with the GamePlayer:

<pre><code>[...]

/*
 * Creates a list for GameObjects and adds them automatically to it (if true is passed in)
 * As long as there is no new ObjectSpace created new GameObjects will automatically add themselves to this space
 * (You can still work around that)
 */
ObjectSpace space = new ObjectSpace(true);

/* 
 * Creates a GamePlayer. It will handle GameLogic.
 * Pass in an empty GameState so it will set up an empty Game.
 */
GamePlayer game = new GamePlayer(GameStats.Empty());

/*
 * Tell the GamePlayer to update and handle all Objects in this space.
 */
game.addSpace(space);

[...]
</code></pre>

### Adding GameObjects...

<pre><code>[...]

/*
 * Creating a Space which will automatically add GameObjects
 */
ObjectSpace space1 = new ObjectSpace(true);

/*
 * obj1 will be added to space1
 */
GameObject obj1 = new GameObject();

/*
 * Creating a new ObjectSpace ... 
 * Now all objects are added to this Space from now on
 */
ObjectSpace space2 = new ObjectSpace(true);

/*
 * Creating an ObjectSpace which will not automatically add new GameObjects to itself
 * You have to add GameObjects manually now
 */
ObjectSpace space3 = new ObjectSpace(false);

/*
 * obj2 will be added to space2 (not to space3 !)
 */
GameObject obj2 = new GameObject();

[...]</code></pre>

### Not adding GameObjects:

<pre><code>[...]

/*
 * Make the Current space ignore the next GameObject
 */
ObjectSpace.Ignore(1);

/*
 * Create a GameObject without automatically adding it:
 */
GameObject obj3 = new GameObject("MrNoSpace");

/*
 * Adding the GameObject to a Space manually
 */
space3.add(obj3);



/*
 * Ignore next 4 Objects:
 */
ObjectSpace.Ignore(4);

GameObject obj4 = new GameObject("O1"); //None of these is added to a Space
GameObject obj5 = new GameObject("O2");
GameObject obj6 = new GameObject("O3");
GameObject obj7 = new GameObject("O4");

/*
 * Ignore Objects until you say so:
 */ 
ObjectSpace.IgnoreStart();

GameObject obj8 = new GameObject("O5");
GameObject obj9 = new GameObject("O6");
GameObject obj10 = new GameObject("O7");

ObjectSpace.IgnoreStop();


/*
 * Canceling the automatic adding:
 */
ObjectSpace space4 = new ObjectSpace(true);

ObjectSpace.CloseOpenSpace();

/*
 * Creating a GameObject. It will not be added to an ObjectSpace.
 */
GameObject newObject = new GameObject("Thomas");


[...]</code></pre>

### Getting Objects from a Space

<pre><code>[...]

/*
 * Get the first GameObject with a specific name
 */
GameObject namedObject = space3.getFirstObject("Peter3");

/*
 * Get all GameObjects with a specific name
 */
GameObject[] namedObjects = space3.getObjects("Peter3");

[...]
</code></pre>

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GamePlayer)" class="previous">&laquo; GamePlayer |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(Tag-System)" class="next">Tag-System &raquo;</a>