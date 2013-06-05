Example API-

    >>> t = Symbol('t')
    #Define global frame and time
    >>> frame = RefFrame('frame', dim = 3, time_var = t)
    >>> system_a = CoordSysRect('system_a', frame, vars = [a_x, a_y, a_z])
    #a_x etc are Symbols. If not specified, they will default to symbols of type Symbol('system_a_e1')
    #Next line is important
    >>> system_a.basis(0) == Vector(system_a, [1,0,0])
    True
    #Define axis_AB. Taken simple for now, could be any vector defined in A
    >>> axis_AB = system_a.basis(2)
    >>> theta_AB = Symbol('theta_AB')
    #Define B as being oriented in a certain way to A
    >>> system_b = CoordSysRect('system_b', frame, vars = [b_x, b_y, b_z])
    >>> system_b.orient(system_a, translate = [], rotate = ['Axis', [theta_AB, axis_AB]])
    #Define system C as required
    >>> system_c = CoordSysSph('system_c', frame', vars = [r, phi, theta])
    #As of now, I am not sure how we will rotate C as Stefan specified
    #Define the scalar fields
    >>> sfield1 = ScalarField(system_a, a_x + 2 * a_y)
    >>> sfield2 = ScalarField(system_b, b_x**2)
    >>> vfield = 3 * r * system_c.basis(0) + r * system_c.basis(1)
    >>> sfield3 = sfield1 + sfield2
    >>> sfield3.express(system_a)
    a_x + 2*a_y + (a_x*cos(theta) + a_y*sin(theta))**2
    >>> gradient(sfield3, system_b)
    (2*b_x + sin(theta) + cos(theta)) * system_b.b1 + (-sin(theta) + cos(theta)) * system_b.b2

# TODO

Just add an 'x' to whatever you consider finished (like this [x]).

- [ ] Try to format the wikipage somewhat better. Instead of comments (hard to read) just use text. Think of this as if it is writing a tutorial for you future module meant for people that have never seen it. Do not answer questions below, just make the answer obvious in the tutorial above.
- [ ] The origins of system_a, system_b and system_c are at different points (A, B and C respectively). In the example above all origins seem to be the same point. 
- [ ] The python variables `a_x, a_y, a_z` and `b_x, b_y, b_z` are never created. `CoordSysRect('system_a', frame, vars = [a_x, a_y, a_z])` will just raise `NameError: name 'a_x' is not defined`
- [ ] You use `system_b.orient(...)` does this mean that coordinate systems are mutable objects?
- [ ] What is `sfield3.express(system_a)` doing? Is it modifying the sfield3 object?