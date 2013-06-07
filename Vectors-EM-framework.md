The inspiration for the RefFrame/ CoordSys framework has been taken from [this article](http://en.wikipedia.org/wiki/Frame_of_reference#Different_aspects_of_.22frame_of_reference.22).

_Important points to be noted_ -

"An observational frame (such as an inertial frame or non-inertial frame of reference) is a physical concept related to state of motion."

"An observer in an observational frame of reference can choose to employ any coordinate system (Cartesian, polar, curvilinear, generalized, …) to describe observations made from that frame of reference. A change in the choice of this coordinate system does not change an observer's state of motion, and so does not entail a change in the observer's observational frame of reference."

"The idea of a reference frame is really quite different from that of a coordinate system. Frames differ just when they define different spaces (sets of rest points) or times (sets of simultaneous events). So the ideas of a space, a time, of rest and simultaneity, go inextricably together with that of frame. However, a mere shift of origin, or a purely spatial rotation of space coordinates results in a new coordinate system. So frames correspond at best to classes of coordinate systems."

Let us look at the steps involved in the solution of a sample problem - 

The global Symbol for time and the global frame are defined. For a given RefFrame, the sense of 'time' is 
SAME for all coordinate systems defined in it. Hence, all coordinate systems defined within a global RefFrame use the same symbol for time.

    >>> t = Symbol('t')
    >>> frame = RefFrame('frame', dim = 3, time_var = t)

Define a rectangular coordinate system as an instance of CoordSysRect, specifying variables you define. If the coordinate variables are not defined by the user, they default to symbols of type 'CoordinateSymbol(systemname_e1)'.

    >>> A = Point('A')
    >>> a_x, a_y, a_z, b_x, b_y, b_z = CoordinateSymbols('a_x, a_y, a_z, b_x, b_y, b_z')
    >>> system_a = frame.attach_system(name = 'a', 'rectangular', origin = A, vars = [a_x, a_y, a_z])

The variables a_x, a_y and a_z are automatically linked with the system they are used in. Hence `a_x.system()` returns system_a. Plus, `system_a.varlist()` returns a tuple of all the variables defined in it Because a coordinate system needs a frame of reference, only a frame can initialize a coordinate system. The type of the system is defined while attaching via a string. By default, its rectangular. The attach function automatically initialises an object of the corresponding class.

**Comment** from Gilbert: Is the introduction of Point here really necessary, vs just introducing a translation vector on coordinate system creation?

[I would prefer a translation vector. I just introduced Point because Stefan used points to denote origins of the systems. However, using just translation vectors is a better option. Stefan agrees? But again, if Prasoon is thinking of allotting coordinates to every point in a system wrt an origin, its existence may be necessary. He should comment on this.]

To get the ith basis vector(starting from 1), use systemname[i]

    >>> system_a[1] == Vector(system_a, [1,0,0])
    True

Define system_b, which has an origin at B (which has a certain position vector with respect to Point A, the origin of system_a). The definition of origins helps to determine translation of one system with respect to another. (As of now, the API of Points is same as that of mechanics module)

    >>> B = Point('B')
    >>> B.set_pos(A, system_a[1])
    #Define axis_AB. Taken simple for now, could be any vector defined in A
    >>> axis_AB = system_a.basis(2)
    >>> theta_AB = Symbol('theta_AB')

Orient system_b in a certain way with respect to system_A. Like the current mechanics framework, the orientation of one system with respect to another can be changed. Rotational orientation can be changed with 'orient' function, for translation, just redefine the position of origin of one with respect to the other.

'orient' function will change the behaviour of functions like `vector.express(system)`. In a way, the, the systems are mutable, but only as far as orientations and location of origin is concerned. All other factors remain same.

    >>> system_b = frame.attach_system(name = 'b', frame, origin = B, vars = [b_x, b_y, b_z])
    >>> system_b.orient(system_a, translate = [], rotate = ['Axis', [theta_AB, axis_AB]])

Define system C as required

    >>> C = Point('C')
    >>> C.set_pos(A, 2 * system_a[2] + system_b.basis[1])
    >>> system_c = frame.attach_system(name = 'c', 'spherical', frame', vars = [r, phi, theta]))

CoordSysRect, CoordSysSph are classes of coordinate systems. However, for reasons already explained, a user will not initialise a coordinate system, he will do it via a frame. Hence,

    >>> system_c == frame['c']
    True
    >>> type(system_c)
    ...CoordSysSph

**Comment** from Gilbert: Does a user do anything with a coordinate system besides access its basis vectors?

[CoordSys will have functions for accessing basis vectors, the coordinate variables, and orienting it with respect to some other system attached to the SAME frame]

TODO: Rotate C

Define the scalar fields. CoordinateSymbols of more than one coordinate systems can be used in definition of one scalar field.

    >>> sfield1 = ScalarField(a_x + 2 * a_y)
    >>> sfield2 = ScalarField(b_x**2)

**Comment** from Gilbert: Can you list all the possible operations someone would do with a scalar field? e.g. re-expression, gradient, ...?

Operations on scalar fields-

1. Re-expression in other systems

2. Gradient

3. Laplacian

4. Testing equality (supposing the same scalar field has been expressed in different ways)

5. Substitution (finding value at a particular point in a particular system)

A vector field will be an instance of (a subclass of?) Vector

    >>> vfield = 3 * r * system_c[1] + r * system_c[2]
    >>> sfield3 = sfield1 + sfield2

ScalarFields and Vectors can be expressed in any system

    >>> sfield3.express(system_a)
    1 + a_x + 2*a_y + ((a_x + 1)*cos(theta) + a_y*sin(theta))**2
    >>> gradient(sfield3, system_b)
    (2*b_x + sin(theta) + cos(theta)) * system_b[1] + (-sin(theta) + cos(theta)) * system_b[2]

Like the sympy.physics.mechanics module, `sfield3.express(system_a)` creates another instance. Doing `sfield3.express(system_a)==sfield3` returns `True`. This will be done similar to the way '==' has been overloaded in the current mechanics module for Vector. Instead of a structural comparison, it will focus on the VALUEs of the fields in a common system (that's how equality of fields should be tested). Functions like 'subs', 'atoms' will work on the class.

**Comment** from Gilbert: equality comparisons between scalar fields seem like they would be impossible to perform without their own class (i.e., just representing scalar fields as a SymPy Expr wouldn't work).
**Comment** from Gilbert: Actually, thinking about this, if we did CoordSys.express(some_scalar_field), that would work if some_scalar_field was an Expr, as the CoordSys would know what its coordinate variables are, and those of the other coordinate systems that have been defined relative to it.

[Yup, `system.express(sfield)` would work. Its that or the other way round (I prefered that way to be consistent with the current vector.express() method) The only problem remaining is the equality of fields. A user could check by -

1. Find the system to which any one of the CoordinateSymbols in the expression belongs

2. Express both fields in same system and then equate in the usual way

We could have a function like 'equate_fields' if we are intent on avoiding a new class.]


**Comment** from Gilbert: Right now, in sympy.physics.mechanics, ReferenceFrames allow the user to set custom names for basis vectors, and custom LaTeX strings. which should be kept. See: [http://docs.sympy.org/0.7.2/modules/physics/mechanics/advanced.html#referenceframe](http://docs.sympy.org/0.7.2/modules/physics/mechanics/advanced.html#referenceframe)

# TODO

Just add an 'x' to whatever you consider finished (like this [x]).

- [x] Try to format the wikipage somewhat better. Instead of comments (hard to read) just use text. Think of this as if it is writing a tutorial for you future module meant for people that have never seen it. Do not answer questions below, just make the answer obvious in the tutorial above.
- [x] The origins of system_a, system_b and system_c are at different points (A, B and C respectively). In the example above all origins seem to be the same point. 
- [x] The python variables `a_x, a_y, a_z` and `b_x, b_y, b_z` are never created. `CoordSysRect('system_a', frame, vars = [a_x, a_y, a_z])` will just raise `NameError: name 'a_x' is not defined`
- [x] You use `system_b.orient(...)` does this mean that coordinate systems are mutable objects?
- [x] What is `sfield3.express(system_a)` doing? Is it modifying the sfield3 object?
- [ ] Rotate system_c as Stefan suggests
- [x] `sfield3.express(system_a) == sfield3` being True means that `==` will not do structural comparison. This is not the way sympy works, mainly because it will break all tree-manipulation routines.
- [x] Will `subs`, `atoms`, `free_symbols`, `has`, etc work on these?
- [x] Why is the `ScalarField` class necessary? I do not see any use for it. __All__ the information is already present in the `Symbol` instance that you use.