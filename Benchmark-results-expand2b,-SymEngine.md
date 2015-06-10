To keep track of the benchmark results of `expand2b` benchmark of SymEngine.

On `master`:
```
95ms
95ms
94ms
95ms
100ms
95ms
94ms
94ms
94ms
94ms
```
Max: 100ms   
Min: 94ms   
Average: 95ms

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