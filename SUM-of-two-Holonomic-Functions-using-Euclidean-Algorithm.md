A holonomic function can be represented by the differential equation it satisfies. Ore polynomials can be used to represent such differential equations. The particular case of Ore polynomials which we will deal with are the differential operators.<br>
Let's take for example a holonomic function say<br> 
`exp(x)`: The differential equation it satisfies is `f(x) - f'(x) = 0`<br>
This can also be written as `(Dx - 1).f(x) = 0`<br>
Where `Dx-1` is the differential operator(also an Ore polynomial). The operator `Dx` satisfies the multiplication rule `Dx*a = a*Dx + a'`. For instance `Dx*x = x*Dx + 1`.<br>
An operator L acting on f such that L.f = 0 is called an annihilator of f. Thus the annihilator of `exp(x)` is `Dx-1`. Let annihilator of two functions f and g be L and M respectively, then annihilator of `f + g` is given by `LCLM(L, M)` where LCLM stands for least common left multiple which can be obtained by using the Extended Euclidean Algorithm.