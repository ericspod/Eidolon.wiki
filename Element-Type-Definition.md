All meshes are composed of elements which are mathematically defined in terms of shape, basis functions, and order. An element's data is represented by nodes which equate to spatial positions in n-dimensional space or values in an n-dimensional field. Elements are therefore composed of discrete data points and their type definition describing how data is represented continuously.

The simplest element is a 0-dimensional point representing data at a discrete location. This element has no shape nor dimension thus no interpolation scheme is necessary and its type definition is trivial.

A line is a 1-dimensional object projects into some n-dimensional space. The simplest is a linear (order 1) line defined by two data points and a linear interpolation basis function. Given a value `xi` from 0 to 1 representing the 1-dimensional interpolation between the line points `a` and `b`, the basis function is:

    B(xi,a,b) = a*(1-xi)+b*xi

