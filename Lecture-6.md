## Python Performance Tuning
### Setup 

- Install `line_profiler`, using either `pip install line_profiler` or `conda install line_profiler`

### What is profile?

#### Profiling

#### Deterministic profiling
- Monitor all function calls/returns and other events
- Precise timing
- By instrumenting the program - inserting intructions into the program that collect this timing information

#### Statistical profiling 
- Randomly samples the effective instruction pointer
- Less overhead, but less precise

### Python **standard** profiling modules

#### `cProfile`

#### `profile`

#### Non-standard `line_profiler`, but popular for ipython & juputer-notebook