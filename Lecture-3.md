## Lecture 3 Python Performance Tips

### Language Traits
* Python is a dynamic interpreted language.
* The flexibility of dynamic languages comes at a cost in terms of performance.
* There are ways to improve the performance of Python, but it will never be as fast as compiled languages.

### Timing Python Code
* `timeit` module, `timeit.timeit(my_function, number=100000)`. Only need to pass in the name of the function.
* In IPython, use the `%timeit -n <loops>` or `%%timeit -n <loops>` magic functions. Requires the function call my_function() itself.
* `%timeit my_function` is different `%timeit my_funciton()`, the first one is trying to reference a variable rather than call the function


###

