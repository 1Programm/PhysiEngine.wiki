<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-engine-%5B1%5D-(ObjectSpace)" class="previous">&laquo; ObjectSpace |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B3%5D-(GameObject)" class="next">GameObject &raquo;</a>

# - Tag System -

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

### Using Tags in the ObjectSpace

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

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-engine-%5B1%5D-(ObjectSpace)" class="previous">&laquo; ObjectSpace |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B3%5D-(GameObject)" class="next">GameObject &raquo;</a>