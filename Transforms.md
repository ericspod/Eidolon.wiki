This pages discusses 3D transforms and their definition in Eidolon. Transforms are present in image data to define where in space images are placed, whereas meshes are generally defined in world coordinates and so do not need associated transforms. Both image and mesh data can use transforms to define how they may be moved around in space. 

In regards to Eidolon and visualizing the sort of data it is defined for, a transform represents a map from one coordinate space to another. Apply a transform to a point will move it from one position in 3D space to another, applying the inverse of the transform will have the opposite effect. Affine transforms are those which transform space uniformly, that is any point anywhere in space will be transformed in the same manner relative to the origin. Transforms can be multiplied together to produce another, however it is important to note that the product of affine transforms is not always affine itself.

The affine transforms to consider are translation (moving points linearly in space), rotation (rotating points around the origin by a certain angle around a certain axis), and scale (multiple all points by values). These can be represented as 4x4 matrices:

 * Translation:
    [1 0 0 x]
    [0 1 0 y]
    [0 0 1 z]
    [0 0 0 1]
