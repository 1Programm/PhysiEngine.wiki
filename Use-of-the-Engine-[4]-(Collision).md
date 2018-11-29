<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B3%5D-(GameObject)" class="previous">&laquo; Previous |</a>
<a href="#" class="next">Next &raquo;</a>

# - Collision -

The Collision can be splitted into two main parts:
1. **Collision detection** (Getting Information about the Collision if there is one)
2. **Collision Solution** (Moving the object so that it will not collide anymore)

There are many types of Colliders, which **detect** the Collision:
* AABB   -> The AABB (Axis Aligned Bounding Box) is just a rectangle around the object, which will not rotate.
* Circle -> The Cirle kinda explains itself ... It is a circle (;D) around the object.
* 2DBox  -> The 2DBox is a Rectangle, which is rotated according to the rotation of the player.
// Unsure if it will be implanted:
* ModelCollider -> This collider will take the model of the Object (if there is one) and will try to mask it. So that this would be the most precise collision detection but also the most resourceful one...



<a href="https://github.com/1Programm/PhysiEngine/wiki/Use-of-the-Engine-%5B3%5D-(GameObject)" class="previous">&laquo; Previous |</a>
<a href="#" class="next">Next &raquo;</a>