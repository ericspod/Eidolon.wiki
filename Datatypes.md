### Primitives 

A few primitive types have been defined in the C++ headers for binding with Python. The following are the importance ones you'll encounter:

```c
typedef double real; // real value data type for internal code and file formats
typedef unsigned int sval; // size value, fixed at 32bits even on 64bit platforms
typedef unsigned int rgba; // 32bit color data type
typedef unsigned int indexval; // index value data type for internal code and file formats
```

In Python, real is equivalent to **float**, and the three integer types to **int**.

### vec3 


This class is defined in C++ and used extensively in both languages. It obviously defines the basic 3D vector type with the standard sets of operators. 

### rotator 

This class represents a rotation in 3D space. It internally uses quaternions to represent this rotation but can be constructed in a number of ways. Multiplying rotators together produces a compound rotator representing both operations. Multiplying a vec3 object on the right-hand side of * will rotate that vector in space around the origin. 

**Axis Form:** Given an axis vector **v** a rotation of **r** radians around **v** can be constructed as such::

```python
r=rotator(v,r)
```

**Vector Form:** Given vector **v1** and **v2**, a rotation around the axis **v1.cross(v2)** to rotate from **v1** to **v2** can be constructed as such:

```python
r=rotator(v1,v2)
```

This is useful, for example, in defining the rotation from a reference plane normal to an actual normal. Image planes are defined with Z+ axis as the normal for unrotated planes, so for a plane with normal **v**, **rotator(vec3(0,0,1),v)** defines the transform to align any vector with that plane.

**Matrix Form:** Given a rotation matrix of the form

```
a b c 0
d e f 0
g h i 0
0 0 0 1
```

a rotator can be constructed to represent the same transform with this constructor:

```python
r=rotator(a,b,c,d,e,f,g,h,i)
```

**Euler Angles:** The yaw/pitch/roll angles can be extracted from a rotator with the named accessor methods, as well as **getEulers()** in Python which returns a 3-tuple of values:

```python
yaw,pitch,roll=r.getEulers()
```

A rotator can also be constructed from these angles:
```python
r=rotator(yaw,pitch,roll)
```

### Matrix<T>

This template class is accessible in Python for the types vec3, color, real, and indexval. These are respectively named **Vec3Matrix**, **ColorMatrix**, **RealMatrix**, and **IndexMatrix**.


