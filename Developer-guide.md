A list of tips & tricks.

General
-------

- no magic constants in code
- check for all types (`AliasSeq`)
- avoid unnecessary templates
- if possible, replace if with switch

APIs
----

- avoid constraints for internal API
- don't duplicate API headers for internal functions
- provide `const` guarentees for parameters
- use at least `scope` for function parameter (combine with `const` to `in`)
- all non public code should be in internal

std.math
--------

- no `^^` -> use pow (^^ isn't lowered to pow, this is an open bug in D)
- `std.math.sgn` -> `std.math.copysign`
- instead of `std.math` use mir.internal.math if possible (aliases to LLVM internals)

Data objects
------------

- order structs after types (bool and enums at bottom)
- functions after `this` constructor