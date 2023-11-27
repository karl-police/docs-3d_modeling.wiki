Armatures are used for bones or something.

**Resources:**
* https://www.youtube.com/watch?v=cZ3o5tjO51s


# Creating an Armature and add Bones

**Armatures** can be created just like the other most common objects, by going to ``Add > Armature``.

A new Armature automatically comes with a bone.

These don't draw over things by default, so it's very useful to toggle **In Front** on.

<img src="https://github.com/karl-police/docs-3d_modeling/assets/12023782/118d784d-b7d1-4ef8-9fee-1b959a0e5e69"
height=150px
/>

<br>

## Parenting the Armature
There are multiple ways to do this, and it's very important to watchout on that.

A common one is selecting the things and then the Armature, and then use ``CTRL + P`` or at "Object" on the menu and then select this:

<img src="https://github.com/karl-police/docs-3d_modeling/assets/12023782/35ccf6a9-e67b-498e-b682-994ea4c59467"
height=210px
/>

### Adding additional objects to the Armature
This can be achieved by using ``CTRL`` to select objects

<img src="https://github.com/karl-police/docs-3d_modeling/assets/12023782/dcb7e276-e2d5-43a1-b57a-cfcfc1142fc7"
height=90px
/>

and then do the same process as above.

<br>

## Adding additional Bones
There are also multiple ways to do this, and this is also another thing to watchout for.

Bones are visuallized as those pyramid lines by default and have that sort of start and end. The thing that matters is the main start of the bone, that's the actual position in point or something.


Bones can be Connected or also not.

Using the **Edit Mode** and **Extrude**, bones can additionally be added, but those will automatically be connected. This method may not seem good for non-character rig type of models.

To avoid that, one can just Duplicate the Bone and then position it to the center of the mesh, utilizing the 3D Cursor.

### Hierarchy

With the same concept of "Parents" and "Childs", bones move relatively to that concept, unless set differently.



***
**NOTE:** Generally in games at least, you'd parent all bones into a **Root Bone**, and move on from there. Where the Root Bone is responsible for moving the entire Model _(for purposes of animation and etc.)_

For **Player Models** as example, you'd want the root to be at the same position, to avoid issues for changing/swapping the Player Model. This may depend on game engine and etc. so it's useful to test or look-up their docs first.

Same should go for child bones on certain things as well.
***



To parent bones, simply select the bones and then the last selection should be the bone, to parent the selection to.
Using ``CTRL + P`` you get this:

<img src="https://github.com/karl-police/docs-3d_modeling/assets/12023782/fb06154d-fbd7-48e2-9ce3-c9ae916345b7"
height=70px
/>

**Keep Offset** would be ideal for position based bones.

<img src="https://github.com/karl-police/docs-3d_modeling/assets/12023782/86d32d8f-4243-4347-8c00-4e4c0ea5f345"
height=70px
/>

<br>


## Vertex Groups
It seems that by default at least, Vertex Groups and Bones are named the same. If you name a Vertex Group the same name as a standard Bone, the bone will then be able to transform stuff in Pose Mode.

**Renaming** a bone will automatically also re-name the corresponding Vertex Group.

### Assign Meshes to Bones

You'd have to select the entire Mesh in Edit Mode and assign a Vertex Group that is named like the Bone you wanna assign the mesh to.