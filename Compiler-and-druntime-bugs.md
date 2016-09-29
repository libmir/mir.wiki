### Better C
(TODO)
### DIPs
#### Mir DIP 1 Variadic template parameters with the same time.

##### Problem
Most ndslice API accepts variadic list of integers.
```d
size_t i;
sizediff_t j;
int k;
uint p;

// (1, 1U, 1UL, 1L) x
// (2, 2U, 2UL, 2L) x
// (3, 3U, 3UL, 3L) = 4 ^^ 3 = 64 identical variants
auto cube = slice!double1(1, 2, 3);

// 64 identical variants with i, j, k, p
auto v = cube[i, j, k];
```
##### Solution
`T[]` can be added to a template variadic name.
```d
void foo(size_t[] Index...)(Indexes index)
{
    ...
}
```

### Phobos bugs (std.math, std.complex, std.numeric and others)
(TODO)
### DMD FE floating point bugs
(TODO)
### DMD BE floating point bugs
(TODO)

### DMD performance Issues
1. Small static arrays should be allocated in registers if possible. [16489](https://issues.dlang.org/show_bug.cgi?id=16489)
2. Broadcast scalar to simd vector. [16488](https://issues.dlang.org/show_bug.cgi?id=16488)
3. Generic routines to pack and unpack real and imaginary parts. [16550](https://issues.dlang.org/show_bug.cgi?id=16550)
4. AVX & AVX2 floating point vector arithmetic. [16559](https://issues.dlang.org/show_bug.cgi?id=16559)
5. Generic unaligned load/store like (like LDC loadUnaligned and storeUnaligned). [16558](https://issues.dlang.org/show_bug.cgi?id=16558)
6. Prefetch intrinsics like in LDC. [16560](https://issues.dlang.org/show_bug.cgi?id=16560)
