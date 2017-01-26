The Catmull-Rom basis definition is a modified form of cubic Hermite whereby adjacent control points in world space can be used as control point derivatives. 
This has the advantages that derivative control points don't need to be calculated, elements will definitely intersect their control points, adjacent elements using each other's control points as derivatives will maintain C1 continuity between them, and an object defined by multiple elements will be guaranteed to have C1 continuity throughout its xi space.

The Catmull-Rom basis allows continuous elements to be define easily without having to calculate derivatives, which can be demonstrated by comparing line segments defined with cubic Hermite and Catmull-Rom bases.
A line is defined as the quadruple *(dx,x,y,dy)* where *x* and *y* are points in space and *dx* and *dy* are their derivatives. 
Given four vertices in space *a*, *b*, *c*, and *d*, three lines can be defined as the sets *(a,a,b,c)*, *(a,b,c,d)*, and *(b,c,d,d)*.  

The figure below plot these lines using first the cubic Hermite basis function and then the Catmull-Rom basis function.
The cubic Hermite lines are not C1 continuous thus demonstrating that derivative value distinct from the given vertices must be calculated to create continuity, whereas the Catmull-Rom lines do not require this.

[[linecompare.png]]

[[catmullrombasis1.png]]

