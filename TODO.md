### Mir
1. Improve `ndslice` package:
  - Improve documentation.
  - Add Multidimensional concatenation utilites. (@9il)
  - Add `allStrided` function. (9il)
  - `ndslice.allocation` a module for creating in-memory slices, which should be integrated with `std.experemental.allocator`. (@9il)
  - Add `toHash` function based on [upcoming murmurhash3 implementation](https://github.com/D-Programming-Language/phobos/pull/3916).
  - Add various format specifications based in [std.format](http://dlang.org/phobos/std_format.html#.FormatSpec).
2. `fft` a pacakge for multidimensional Fast Fourier transform.
3. `las` a package for linear algebra subprograms. See also [announce at forum](http://forum.dlang.org/thread/nilhvnqbsgqhxdshpqfl@forum.dlang.org).
4. `la` a package for linear algebra.
5. `sparse` a package for sparse matrixes.
6. `random` an extension of `std.random`.
  - 'flex' a BSL [Tinflex](https://cran.r-project.org/web/packages/Tinflex/Tinflex.pdf) implementation. Tinflex is Universal Non-Uniform Random Number Generator.
  - 'nonuniform' - a collection of non Non-Uniform Random Number Generators.

### Phobos
1. `log*` and `exp*` function should be implemented for `float` and `double` types. This is blocker for many other improvements.
2. `std.random` should be split into package with few modules.
3. Discuss with D community a new Phobos prefix `sci`, which could replace the Mir library.

### Language
1. Add traits `targetHas`. Example `__traits(targetHas, "AVX2")`. This feature is required by `las`.
2. Remove automatic precision extension for *Floating Point Intermediate Values* and *Floating Point Constant Folding*. See http://dlang.org/spec/float.html. The reasons are:
  - This is pure evil for science and commercial science.
  - It is impossible to make workaround for automatic precision extension without a huge headache.
  - It is blocker for precise summation algorithms in `las`.
  - Special attribute can be introduced like `@fastmath`.
  - Optimisation is insignificant.
  - Modern platforms follow IEEE 754.
  - FP precision extension can be easily implemented with generic math library.
  - Only 32bit X86 target (and probably only DMD) affected by this feature.

### Compilers
1. Determine and fix [DMD bugs with floating points](https://github.com/D-Programming-Language/phobos/pulls?q=is%3Aopen+is%3Apr+label%3A%22FP+magic+with+dmd%22).
2. Implement `targetHas` traits.