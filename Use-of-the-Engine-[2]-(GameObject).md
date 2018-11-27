# - GameObject -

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


[...]</code></pre>

### Components 

<pre><code>[...]

/*
 * Creates a named GameObject
 */
GameObject obj1 = new GameObject("obj1");

/*
 * Adds a 
 */
obj1.addComponent(new Image("res/testImage.png"));

[...]</code></pre>