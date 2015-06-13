To keep track of the benchmark results of [`expand2b`](https://github.com/sympy/symengine/blob/master/benchmarks/expand2b.cpp) benchmark of [SymEngine](https://github.com/sympy/symengine).

Benchmark used
```
f = (x + y + z + w)**15
f * (f + w)
```
Result being a 6272 term expression

Results of `expand2` <br/>
[`expand2`](https://github.com/sympy/symengine/blob/master/benchmarks/expand2.cpp) uses regular SymEngine expressions
```
873ms
884ms
866ms
884ms
880ms
910ms
880ms
913ms
870ms
869ms
```
Results of `expand2b` <br/>
[`expand2b`](https://github.com/sympy/symengine/blob/master/benchmarks/expand2b.cpp) uses the structure and `poly_mul` that resides in the [`rings`](https://github.com/sympy/symengine/blob/master/src/rings.cpp)
```
94ms
95ms
95ms
101ms
95ms
95ms
96ms
95ms
95ms
95ms
```
Results of `expand2c` with Kronecker packing
[`expand2c`](https://github.com/Sumith1896/csympy/commit/2cad307933f246e290ceb652e54de7cdd7155075) uses the packed structure of Polynomial and `poly_mul2` which can be found [here](https://github.com/Sumith1896/csympy/commit/d46647ebf73c485a82e1fc506b40afc30c54169c)
```
71ms
72ms
71ms
75ms
71ms
74ms
75ms
71ms
70ms
71ms
```
Results of `expand2c` with Kronecker packing + `piranha::integer`
The most recent `expand2c` uses the structure that uses `piranha::integer` from [Piranha](https://github.com/bluescarni/piranha). The new `rings.cpp` can be found [here](https://github.com/Sumith1896/csympy/blob/packint/src/rings.cpp)
```
28ms
29ms
28ms
28ms
28ms
28ms
28ms
28ms
28ms
27ms
```

Maximum: 29ms <br/>
Minimum: 27ms <br/>
Average: 28ms <br/>

#####[`Piranha`](https://github.com/bluescarni/piranha) results
The [`fateman1_perf`](https://github.com/bluescarni/piranha/blob/master/tests/fateman1.hpp) was re-written with the following benchmark. <br/>
Sample execution:
```
sumith@sumith-Lenovo-Z50-70:~/github/piranha/tests$ ./fateman1_perf 1
Running 1 test case...
 0.013361s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (74.8%)

*** No errors detected
Freeing MPFR caches.
Setting shutdown flag.
```
Result of 10 executions
```
0.013346s wall, 0.020000s user + 0.000000s system = 0.020000s CPU (149.9%)

0.013679s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (73.1%)

0.013225s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (75.6%)

0.013286s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (75.3%)

0.013125s wall, 0.020000s user + 0.000000s system = 0.020000s CPU (152.4%)

0.013334s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (75.0%)

0.013313s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (75.1%)

0.013577s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (73.7%)

0.013305s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (75.2%)

0.013394s wall, 0.010000s user + 0.000000s system = 0.010000s CPU (74.7%)
```
Maximum: 13.679 ms <br/> 
Minimum: 13.125 ms <br/>
Average: 13.358 ms <br/>
The wall time is used for comparison and stats.

Note: All the above are first 10 results of execution. <br/>
Inputs received from [Ondřej Čertík](https://github.com/certik) and [Francesco Biscani](https://github.com/bluescarni) 

On a new branch: <br/>
Changes: Used `arr_int4` instead of `vec_int` for monomial mul. `std::array<int, 4>` <br/>
Result: Nice percentage speedup
```
81ms
79ms
81ms
81ms
80ms
80ms
80ms
82ms
81ms
80ms
```
Max: 79ms   
Min: 82ms   
Average: 80.5ms

But using `std::valarray` resulted in slow down, averaged around `112ms`. 
There were very few instances were the syntactic sugar came handy. We are assuming that bottleneck is in memory allocation time, valarray will probably not bring much over vector.
Anyways there might be situations in which it's worth using it over vector, just something to keep in mind.