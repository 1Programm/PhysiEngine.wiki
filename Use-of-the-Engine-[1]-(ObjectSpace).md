# - ObjectSpace -

[(Go to ObjectSpace class)](https://github.com/1Programm/PhysiEngine/blob/master/PhysiEngine/src/com/github/physiengine/engine/ObjectSpace.java)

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

/*
 * Create a GameObject from a Space.
 * This creates an empty GameObject and adds it only to the space3!
 */
GameObject obj3 = space3.add();

/*
 * You can pass in the same parameters as you would when you create a GameObject
 */
GameObject obj4_0 = space3.add("Peter1");
GameObject obj4_1 = space3.add("Peter2", 100, 100);
GameObject obj4_2 = space3.add("Peter3", 100, 200, 2, 1);
GameObject obj4_3 = space3.add("Peter", 200, 100, 3, 2.5f, 90);

/*
 * Getting a GameObject with a specific name
 * (String)
 */
GameObject namedObject = space3.getObject("Peter3");

[...]
</code></pre>

### Tag - System

Tagging objects makes it easier to reference a special group of objects.
You can get all GameObjects witch a special Tag (or Tags) from an ObjectSpace.

When an Object has multiple Tags, the tags are sorted from the Tag with the smallest weight to the one with the highest.

A Tag can have parenting Tags, which will be added to the Object as well (and their parent Tags and their parent Tags ...)

<pre><code>[...]

/*
 * -----------------------------------------------------------------------------------------------------------------------
 * Existing Tags (weight, parents...):
 *
 * - GameElement    (0)                - All Objects in the Game, which are not GuiElements
 * - GuiElement     (0)                - All Objects which are being used to create the GUI
 * 
 * - Entity         (1, GameElement)   - All "living" beings in the Game (They can move)
 * - Item           (1, GameElement)   - All objects in the Game, which can be picked up by someone
 * - Environment    (1, GameElement)   - All objects, that can NOT move (they won't be updated - only displayed)
 * 
 * - Enemy          (2, Entity)        - A living being, which is hostile towards the Player
 * - Friend         (2, Entity)        - A living being, which is on the same "team" as the Player
 * - NeutralEntity  (2, Entity)        - A living being, which is neither hostile towards the Player nor on the same team
 * 
 * - Interactable   (2, Environment)   - An Object which can be activated, used, moved, triggered or some sort of action
 *   (If an Object has Entity and Interactable as Tags, the Environment tag will be deleted and the Object will be updated)
 * -----------------------------------------------------------------------------------------------------------------------
 */


/*
 * Getting existing Tag
 */
Tag tag1 = Tag.Friend;

/*
 * Creating custom Tag
 * (name, weight, parents...)
 */
Tag tag2 = new Tag("MyTag", 10);

Tag tag3 = new Tag("MyTag2", 9, Tag.Enviroment, Tag.Interactable);

/*
 * Adding new Tag to Tag - list
 * You can assign Tags, which will be removed if this tag is added to an object
 * (Tag, removeTags...)
 */
Tag.addTag(tag2);

Tag.addTag(tag3, Tag.GuiElement); // When this tag is added the GameObject can never have a GuiElement - Tag

/*
 * Getting custom Tags...
 */
Tag tag4 = Tag.get("MyTag2"); // tag4 is equal to tag3

[...]</code></pre>

<pre><code>[...]

/*
 * Creating an ObjectSpace which will not automatically add new GameObjects to itself
 */
ObjectSpace space = new ObjectSpace(false);

/*
 * Create a GameObject from the space.
 */
GameObject player = space.add("The Hero", 200, 200);

/*
 * Tagging the object with existing Tags
 */
player.addTags(Tag.Friend);

/*
 * Create a GameObject from the space
 */
GameObject enemy = space.add("Sweet Monster", 100, 200);

/*
 * Tagging the object with a custom new Tag
 */
enemy.addTags(new Tag("MyEnemyTag", 6, Tag.Enemy));

/*
 * Getting Tagged Objects from the space
 * This list will contain the player GameObject
 * (Tag...)
 */
ArrayList<GameObject> taggedObjects1 = space.getObjects(Tag.Friend);

/*
 * Getting Tagged Objects from the space
 * This list will contain the player GameObject and the enemy GameObject
 * (Tag...)
 */
ArrayList<GameObject> taggedObjects2 = space.getObjects(Tag.Entity);

/*
 * Getting the first GameObject with this specific Tag
 * (Tag)
 */
GameObject taggedObject = space.getObject(Tag.Entity); // Returns the player GameObject

[...]</code></pre>