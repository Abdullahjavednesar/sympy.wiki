I am going through the various code generation options for SymPy. Here are
some notes on them.

Note that I plan to improve the code generation, so this document may become
out-of-date (I am writing this on October, 2015).

# Code Generation Submodules

There are several submodules in SymPy relating to code generation, or
otherwise compiling SymPy expressions down to something that can be used to
numerically evaluate them fast.

## Autowrap

- Created by Øyvind Jensen for his 2010 GSoC project.

- Main functions are `autowrap`, `binary_function`, and `ufuncify`.

- All automatically generates code, writes it to disk, compiles it, and
  imports it into the current session.

- It also automatically converts expressions containing `IndexedBase` into
  summations (tensors).

- `autowrap` creates a wrapper using `f2py` or `Cython` and creates a
  numerical function.

- `binary_function` is similar to `autowrap` except the it creates a symbolic
  function, which is evaluated numerically using `evalf`.

- `ufuncify` creates a numpy ufunc. The `f2py` and `Cython` backends create
  "fake" ufuncs (no type conversion; only works on equal length 1-dim
  arrays). The `numpy` backend (default) creates a real NumPy ufunc.
