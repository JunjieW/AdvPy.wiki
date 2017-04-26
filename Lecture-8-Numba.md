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
 

```python
# challenge 2
@numba.jit()
def my_kernel_2(io_array):
    x,y = cuda.grid(2)
    if x < io_array.shape[0] And y < io_array[0].shape[1]
        io_array[x,y] *= 2


# Host Code

# init 2d numpy array

# init kernel settings using (16, 16) thread block, and (16,16) block grid

# call the kernel function

# ? dont' need to clean up????
```
