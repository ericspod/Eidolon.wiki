This pages discusses 3D transforms and their definition in Eidolon. Transforms are present in image data to define where in space images are placed, whereas meshes are generally defined in world coordinates and so do not need associated transforms. Both image and mesh data can use transforms to define how they may be moved around in space. 

In regards to Eidolon and visualizing the sort of data it is defined for, a transform represents a map from one coordinate space to another. Apply a transform to a point will move it from one position in 3D space to another, applying the inverse of the transform will have the opposite effect. Affine transforms are those which transform space uniformly, that is any point anywhere in space will be transformed in the same manner relative to the origin. Transforms can be multiplied together to produce another, however it is important to note that the product of affine transforms is not always affine itself.

The affine transforms to consider are translation (moving points linearly in space), rotation (rotating points around the origin by a certain angle in a certain axis), and scale (multiple all points by values). These can be represented as 4x4 matrices:

 * `T(tx,ty,tz)`: Translation by vector `(tx,ty,tz)`:
```
[1 0 0 tx]
[0 1 0 ty]
[0 0 1 tz]
[0 0 0  1]
```
 * `S(sx,sy,sz)`: Scale by vector `(sx,sy,sz)`:
```
[sx 0 0 0]
[0 sy 0 0]
[0 0 sz 0]
[0 0 0  1]
```
* `Rx(p)`: Rotation along X axis (pitch) by angle `p`:
```
[1     0      0 0]
[0 cos p -sin p 0]
[0 sin p  cos p 0]
[0     0     0  1]
```
* `Ry(r)`: Rotation along Y axis (roll) by angle `r`:
```
[cos r  0 sin r 0]
[0      1     0 0]
[-sin r 0 cos r 0]
[0      0     0 1]
```
* `Rz(y)`: Rotation along Z axis (yaw) by angle `y`:
```
[cos y -sin y 0 0]
[sin y  cos y 0 0]
[    0      0 1 0]
[    0      0 0 1]
```

Since transform values for an image or mesh are usually defined to move the object in space without deforming its shape in any bizarre way, the expected transform given translation, scale, and rotational values would be
``` T(tx,ty,tz)*Ry(r)*Rz(y)*Rx(p)*S(sx,sy,sz) ```.

This will scale the object first, rotate it, then translate it. Other orderings are possible but will have the effect of warping the object in a non-physiological way. This transform is also affine. 

Given this definition of the expected transform, we can specify such objects with the input values only:
```(tx,ty,tz,cx,cy,cz,t,p,r) ```. 