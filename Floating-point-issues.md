Floating point operations can be cruel!
Here are some mistakes that can introduce numerical errors.

List of weird issues with floating points
--------------------------------------------

- [`float` < 0, `double` > 0, `real` < 0](https://gist.github.com/wilzbach/d86ddb98aaaaef5531898b457f8e2a7f)
- [CT and RT differences](https://gist.github.com/wilzbach/ddc216a90c7a86964c637d676f17a32c)
- [32-bit vs. 64-bit have different behavior](https://gist.github.com/wilzbach/afbc2fffd770bfa98c6d353904df687a)
- [Direct vs. intermediate comparison](https://gist.github.com/wilzbach/ed5033e5be08b09dc181972a4f56fb7c)
- ["Same" function, different results](https://gist.github.com/wilzbach/f2e5fc48e76c92fef7eb4f8b55b80e4b)
- [std.math vs C](https://gist.github.com/wilzbach/ec7cc9464e4e8f97689637f23238d510)
- [Linux vs. Windows](https://issues.dlang.org/show_bug.cgi?id=16344)
- [sin with different precision (+/- 0)](https://gist.github.com/wilzbach/3d27d06b55821aa9795deb15d4d47679)

More issues are explained below.

Floating point math isn't distributive!
---------------------------------------

(or why you should _always_ apply additions before multiplications)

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
enum y = -1.0; // -0x8p-3
```

-> Always use `%a` (exact hexadecimal printing) to verify.