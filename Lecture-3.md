## Lecture 3 Python Performance Tips

### Language Traits
* Python is a dynamic interpreted language.
* The flexibility of dynamic languages comes at a cost in terms of performance.
* There are ways to improve the performance of Python, but it will never be as fast as compiled languages.

### Timing Python Code
* `timeit` module, `timeit.timeit(my_function, number=100000)`. Only need to pass in the name of the function.
* In IPython, use the `%timeit -n <loops>` or `%%timeit -n <loops>` magic functions. Requires the function call my_function() itself.
* `%timeit my_function` is different `%timeit my_funciton()`, the first one is trying to reference a variable rather than call the function
* Demo
```IPython
In [1]: import timeit

In [2]: def my_function():
   ...:     y = 3.1415
   ...:     for x in range(100):
   ...:         y = y ** 0.7
   ...:     return y
   ...:

In [3]: print( timeit.timeit(my_function, number=100000) / 100000)
4.44680348346673e-05

In [4]: %timeit -n 100000 my_function()
100000 loops, best of 3: 21.8 µs per loop
```
* Why does it get different? **hint: read the documentation.**





###

