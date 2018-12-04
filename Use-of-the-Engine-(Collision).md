<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GameObject-Component)" class="previous">&laquo; Component |</a>
<a href="#" class="next">Next &raquo;</a>

# - Collision -

# VERALTET !!! MOVE COLLISION TO "COLLIDER" UNDER COMPONENTS


The Collision can be splitted into two main parts:
1. **Collision detection** (Getting Information about the Collision if there is one)
2. **Collision Solution** (Moving the object so that it will not collide anymore)

There are many types of Colliders, which **detect** the Collision:
* AABB   -> The AABB (Axis Aligned Bounding Box) is just a rectangle around the object, which will not rotate.
* Circle -> The Cirle kinda explains itself ... It is a circle (;D) around the object.
* 2DBox  -> The 2DBox is a Rectangle, which is rotated according to the rotation of the player.
// Unsure if it will be implanted:
* ModelCollider -> This collider will take the model of the Object (if there is one) and will try to mask it. So that this would be the most precise collision detection but also the most resourceful one...

<pre><code>[...]

/*
 * Creating an Object with a name, position, size - rotation is set to 0
 */
GameObject obj = new GameObject("Rectangle", 0, 0, 6, 8, 0);

/*
 * Adding the AABB - Collider.
 * This collider will take its parents position and size, to center itself around the object.
 */
obj.addComponent(new AABB());

/*
 * The collider:
 * ° is the Objects position
 *
 *    Width: 6
 * |-----------|
 *  
 * |- - - - - -|   -
 * |           |   |
 * |           |   |
 * |           |   | Height: 8
 * |     °     |   |
 * |           |   |
 * |           |   |
 * |- - - - - -|   -
 * 
 */


/*
 * Rotating the object
 */
obj.getTransform().rotate(90);

/*
 * The collider:
 * ° is the Objects position
 *  
 *  Width: (Don't know xD)
 * |------------------|
 * 
 * |- - - - /\ - - - -|   -
 * |     /      \     |   |
 * |  /            \  |   |
 * /                  \   | Height: (If you want to you can calculate it ;D)
 * \         °        /   |
 * |  \            /  |   |
 * |     \      /     |   |
 * |- - - - \/ - - - -|   -
 * 
 */

/

[...]</code></pre>

<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-(GameObject-Component)" class="previous">&laquo; Component |</a>
<a href="#" class="next">Next &raquo;</a>