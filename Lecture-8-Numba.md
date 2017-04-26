## Lecture 8 Intro to Numba

### LLVM

### JIT 

### Numba
#### Why
  - speed up Python code performance, without using extension to other languages, such as Cython
  - compile part of Python code into native code, then generates optimized machine code using LLVM
  - accomplish only by using annotations
  - good for array-oriented math-heavy Python code
  - generates native code for both CPU and GPU
#### How
  - works at function level, i.e. per function compilation
  - compilation is done on-the-fly (can set to be at import time or run-time) and in-memory
 
