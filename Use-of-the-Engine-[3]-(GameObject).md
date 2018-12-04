<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B2%5D-(Tag-System)" class="previous">&laquo; Previous |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B4%5D-(Collision)" class="next">Next &raquo;</a>

# - GameObject -
[(To GameObject class)](https://github.com/1Programm/PhysiEngine/blob/master/PhysiEngine/src/com/github/physiengine/object/GameObject.java)

### Constructors

<pre><code>[...]

/*
 * Creates an empty GameObject without a name. (Pos: (0,0), Scale:(1,1), Rotation:(0) )
 */
GameObject obj1 = new GameObject();

/*
 * Creates an empty GameObject with a name. (Pos: (0,0), Scale:(1,1), Rotation:(0) )
 */
GameObject obj2 = new GameObject("Herbert");

/*
 * Creates a GameObject with a name and a specific position. (Pos: (100,157.3), Scale:(1,1), Rotation:(0) )
 */
GameObject obj3 = new GameObject("Herbertine", 100, 157.3f);

/*
 * Creates a GameObject with a name, a position and a scale. (Pos: (200,30), Scale:(2,5.5f), Rotation:(0) )
 */
GameObject obj4 = new GameObject("Herbem", 200, 30, 2, 5.5f);

/*
 * Creates a GameObject with a name, a position, a scale and a rotation. (Pos: (34,2110), Scale:(1,0.5f), Rotation:(174) )
 */
GameObject obj4 = new GameObject("Herbem", 34, 2110, 1, 0.5f, 174);

/*
 * You can create an Object without a name:
 */
GameObject obj5 = new GameObject(100, 100, 20, 20, 45);


[...]</code></pre>

### Components 
[(To Components folder)](https://github.com/1Programm/PhysiEngine/tree/master/PhysiEngine/src/com/github/physiengine/components)

There are two ways to add a component:
 - Add a component without a special name:
   <pre><code>[...]
   
   obj.addComponent(new Image());

   [...]</code></pre>
   -> When the components are added without a name, one can get the Component from searching for the Component - Class - Name in lower case.
   <pre><code>[...]

   //For an Image - Component
   obj.getComponent("image");

   //For a Model - Component
   obj.getComponent("model");
   [...]</code></pre>

- Add a component with a special name:
   <pre><code>[...]
   
   obj.addComponent("myImage", new Image());

   [...]</code></pre>
   -> The component is added under the name "myImage"
   <pre><code>[...]

   obj.getComponent("myImage");

   [...]</code></pre>

Further examples: 

<pre><code>[...]

/*
 * Creates a named GameObject
 */
GameObject obj1 = new GameObject("obj1");

/*
 * Adds an Image from a png - file to the GameObject
 * (The Image will only be displayed if the Player has a Model - Component)
 */
obj1.addComponent(new Image("res/testImage.png"));

/*
 * You can also create a color for the display of a GameObject
 * (Remove the Image we just added first ...)
 */
obj1.removeComponent("image");
obj1.addComponent(new Image().setColor(Color.BLUE));

/*
 * You can also create a component with a new name
 * (Remove the Image first ...)
 */
obj1.removeComponent("image");
obj1.addComponent(new Image().setColor(Color.ORANGE), "OrangeImage");

/*
 * You can get the Image now with the new name:
 */
Image orangeImage = (Image)obj1.getComponent("OrangeImage");

/*
 * Adds a Model component to the GameObject.
 * The Model_Rectangle Model is a Rectangle, that is around the position of the GameObject
 * The size would be 20 by 20 Steps
 */
obj1.addComponent(new Model_Rectangle(20, 20));

/*
 * Adds a Controller component to the GameObject.
 * The Controller_Keyboard controller controls the movement of the player via ... you guessed it - the Keyboard
 * The Controller_Keyboard - class takes in a String of 4 chars.
 * The first char would be the key to move upwards, second - left, third - down, fourth - right.
 * You can also leave the constructor blanc (new Controller_Keyboard()) to setup the Controller for the standard - arrow keys
 */
obj1.addComponent(new Controller_Keyboard("WASD"));

/*
 * Add a Material with following attributes:
 *   weight:   100  (Maybe kilograms ...?)
 *   bounce:   0.1f (0 would be a stone - 1 would be rubber)
 *   friction: 20   (If a object collides with this object and moves along the side of it it will slow down depending on this value)
 */
obj1.addComponent(new Material(100, 0.1f, 20));

[...]</code></pre>

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B2%5D-(Tag-System)" class="previous">&laquo; Previous |</a>
<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B4%5D-(Collision)" class="next">Next &raquo;</a>