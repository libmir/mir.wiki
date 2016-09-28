### Better C
(TODO)
### Phobos bugs (std.math, std.complex, std.numeric and others)
(TODO)
### DMD FE floating point bugs
(TODO)
### DMD BE floating point bugs
(TODO)

### DMD performance Issues
1. Small static arrays should be allocated in registers if possible. [16489](https://issues.dlang.org/show_bug.cgi?id=16489).
2. Broadcast scalar to simd vector. [16489](https://issues.dlang.org/show_bug.cgi?id=16489).
3. Generic routines to pack and unpack real and imaginary parts. [16550](https://issues.dlang.org/show_bug.cgi?id=16550).
4. AVX & AVX2 floating point vector arithmetic. [16559](https://issues.dlang.org/show_bug.cgi?id=16559)
5. Generic unaligned load/store like (like LDC loadUnaligned and storeUnaligned) [16558](https://issues.dlang.org/show_bug.cgi?id=16558)
6. Prefetch intrinsics like in LDC [16560](https://issues.dlang.org/show_bug.cgi?id=16560)
