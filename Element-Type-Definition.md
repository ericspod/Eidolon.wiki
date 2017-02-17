All meshes are composed of elements which are mathematically defined in terms of shape, basis functions, and order. An element's data is represented by nodes which equate to spatial positions in n-dimensional space or values in an n-dimensional field. Elements are therefore composed of discrete data points and their type definition describing how data is represented continuously.

The simplest element is a 0-dimensional point representing data at a discrete location. This element has no shape nor dimension thus no interpolation scheme is necessary and its type definition is trivial.

A line is a 1-dimensional object projected into some n-dimensional space. The simplest is a linear (order 1) line defined by two data points and a linear interpolation basis function. Given a value `xi` from 0 to 1 representing the 1-dimensional interpolation between the line nodes `a` and `b`, the basis functions are `B(xi) = [(1-xi),xi]`.

An element's topology defines the relationship between the data points in an element. For a linear line this states which point is the start of the line `a` and which is the end `b`. Node ordering in an element definition is important because the order of basis functions is fixed. The ordering for a linear line is simply `[0,1]` stating the first data point is the node at the start of the line and second at the end, higher order lines are similarly defined from first to last node. Nodes in elements of higher dimensions are sorted by their xi space coordinates in ascending component precedence (ie. sort first by last xi coordinate component), with vertices given first. For example is linear triangle's node ordering defines a counter-clockwise vertex order with indices `[0,1,2]`, while a quadratic triangle defines the same ordering with intermediate nodes provided: `[0,2,5,1,3,4]`.

The following gives the order and xi value of each node in a linear and quadratic example of a line, triangle, and quadrilateral:

[[elemorder1.png]]

## Shape, Basis Functions, Order

An element type definition has a shape which defines the basic geometric shape and topology. Eidolon defines the following shapes for element type definitions:

 * Point
 * Line (Line)
 * Triangle (Tri)
 * Quadrilateral (Quad)
 * Tetrahedron (Tet)
 * Hexahedron (Hex)

The basis functions define how nodes of an element are weighted when summed in the interpolation process. Eidolon defines the Nodal Lagrange basis functions for the above geometries, as well as a few more specialized ones including Catmull-Rom for quadrilaterals and hexahedra only. 

The order of an element defines the order of the basis functions. This meaning varies by basis function type. For Nodal Lagrange this affects what power xi values are raised to in the definition as well as how many nodes an element will have. 

These three components together define the shape of an element, how many nodes if will have, the ordering of these nodes in xi space, and the basis functions and interpolation scheme. Eidolon internally creates these definitions as needed and names them in a standard way: `[Geom][Order][Basis]`. For example, a quadratic Nodal Lagrange tetrahedron definition is named `Tet2NL`. 

