The following example procedure describes the tentative API of the proposed framework.

The global Symbol for time and the global frame are defined.

    >>> t = Symbol('t')
    >>> frame = RefFrame('frame', dim = 3, time_var = t)

Define a rectangular coordinate system as an instance of CoordSysRect, specifying variables you define. If the coordinate variables are not defined by the user, they default to symbols of type 'Symbol(systemname_e1)'.

    >>> A = Point('A')
    >>> a_x, a_y, a_z, b_x, b_y, b_z = Symbols('a_x, a_y, a_z, b_x, b_y, b_z')
    >>> system_a = CoordSysRect('system_a', frame, origin = A, vars = [a_x, a_y, a_z])

To get the ith basis vector(starting from zero to dim-1), use systemname.basis(i)

    >>> system_a.basis(0) == Vector(system_a, [1,0,0])
    True

Define system_b, which has an origin at B (which has a certain position vector with respect to Point A, the origin of system_a). The definition of origins helps to determine translation of one system with respect to another. (As of now, the API of Points is same as that of mechanics module)

    >>> B = Point('B')
    >>> B.set_pos(A, system_a.basis(0))
    #Define axis_AB. Taken simple for now, could be any vector defined in A
    >>> axis_AB = system_a.basis(2)
    >>> theta_AB = Symbol('theta_AB')

Orient system_b in a certain way with respect to system_A. Like the current mechanics framework, the orientation of one system with respect to another can be changed. This will change the behaviour of functions like `vector.express(system)`. In a way, the, the systems are mutable, but only as far as orientations and (possibly) location of origin is concerned. All other factors remain same.

    >>> system_b = CoordSysRect('system_b', frame, origin = B, vars = [b_x, b_y, b_z])
    >>> system_b.orient(system_a, translate = [], rotate = ['Axis', [theta_AB, axis_AB]])

Define system C as required

    >>> C = Point('C')
    >>> C.set_pos(A, 2 * system_a.basis(1) + system_b.basis(0))
    >>> system_c = CoordSysSph('system_c', frame', vars = [r, phi, theta])

TODO: Rotate C

Define the scalar fields with respect to systems. For purely coordinate functions, ScalarField is not essential. However, if we want to support multiple systems with each having a different 'starting point' of time (the time variable 't' will remain global, but one system's t0 may be t itself, while some other system's may be t-5), then defining a field as a function of time in any one of the systems would be simpler with a dedicated class. Gilbert should comment on this.

    >>> sfield1 = ScalarField(system_a, a_x + 2 * a_y)
    >>> sfield2 = ScalarField(system_b, b_x**2)

A vector field will be an instance of (a subclass of?) Vector

    >>> vfield = 3 * r * system_c.basis(0) + r * system_c.basis(1)
    >>> sfield3 = sfield1 + sfield2

ScalarFields and Vectors can be expressed in any system

    >>> sfield3.express(system_a)
    1 + a_x + 2*a_y + ((a_x + 1)*cos(theta) + a_y*sin(theta))**2
    >>> gradient(sfield3, system_b)
    (2*b_x + sin(theta) + cos(theta)) * system_b.b1 + (-sin(theta) + cos(theta)) * system_b.b2

Like the sympy.physics.mechanics module, `sfield3.express(system_a)` creates another ScalarField instance. However, doing `sfield3.express(system_a) == sfield3` returns True. This will be done similar to the way '==' has been overloaded in the current mechanics module for Vector. (again, for this reason, a ScalarField class is better) Instead of a structural comparison, it will focus on the VALUEs of the fields in a common system (thats how equality of fields should be tested). Functions like 'subs', 'atoms' will work on the class, yes. We will just have to define them that way.

# TODO

Just add an 'x' to whatever you consider finished (like this [x]).

- [x] Try to format the wikipage somewhat better. Instead of comments (hard to read) just use text. Think of this as if it is writing a tutorial for you future module meant for people that have never seen it. Do not answer questions below, just make the answer obvious in the tutorial above.
- [x] The origins of system_a, system_b and system_c are at different points (A, B and C respectively). In the example above all origins seem to be the same point. 
- [x] The python variables `a_x, a_y, a_z` and `b_x, b_y, b_z` are never created. `CoordSysRect('system_a', frame, vars = [a_x, a_y, a_z])` will just raise `NameError: name 'a_x' is not defined`
- [x] You use `system_b.orient(...)` does this mean that coordinate systems are mutable objects?
- [x] What is `sfield3.express(system_a)` doing? Is it modifying the sfield3 object?
- [ ] Rotate system_c as Stefan suggests
- [x] `sfield3.express(system_a) == sfield3` being True means that `==` will not do structural comparison. This is not the way sympy works, mainly because it will break all tree-manipulation routines.
- [ ] Will `subs`, `atoms`, `free_symbols`, `has`, etc work on these?
- [x] Why is the `ScalarField` class necessary? I do not see any use for it. __All__ the information is already present in the `Symbol` instance that you use.