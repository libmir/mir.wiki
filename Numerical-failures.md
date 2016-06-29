Floating point operations can be cruel!
Here are some mistakes that can introduce numerical errors

Floating point math isn't distributive!
---------------------------------------

(or why you _always_ should apply additions before multiplications)

Let's consider these two equivalent definitions to represent linear functions:

```
y1 = slope * (x - _y) + _a
y2 = slope * x + intercept
```

where `intercept = slope  * (- _y) + _a`.

Nota bene: If `y2` is written fully: `y2 = slope * x + slope * (- _y) + _a`, we see that the distributive law is used to transform from `y1`. In other words the multiplication occurs _before_ the addition in `y1`.

Now let's see why `y1` is the better representation:

```d
alias S = double;
S slope = 2.87415e+15;
S _a = -0.139631;
S _y = -1.5;
S intercept =  slope  * (- _y) + _a; // 4.31123e+15

S x = -1.5;

S y1 = _a + slope * (x - _y); // -0.139631
S y2 = slope * x + intercept; // 0
```

btw with `real` there's no difference ;-)


Compile-time evaluation uses a different precision
---------------------------------------------------

```d
real x = -1.0; // -0x1p+0
enum x = -1.0; // -0x8p-3
```

Use `%a` (hexadecimal printing) to verify.