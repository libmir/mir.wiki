Discrete Fourier Transform (numpy.fft)
======================================

https://docs.scipy.org/doc/numpy/reference/routines.fft.html

Standard FFTs
-------------

- [ ] fft(a[, n, axis, norm])	Compute the one-dimensional discrete Fourier Transform.
- [ ] ifft(a[, n, axis, norm])	Compute the one-dimensional inverse discrete Fourier Transform.
- [ ] fft2(a[, s, axes, norm])	Compute the 2-dimensional discrete Fourier Transform This function computes the n-dimensional discrete Fourier Transform over any axes in an M-dimensional array by means of the Fast Fourier Transform (FFT).
- [ ] ifft2(a[, s, axes, norm])	Compute the 2-dimensional inverse discrete Fourier Transform.
- [ ] fftn(a[, s, axes, norm])	Compute the N-dimensional discrete Fourier Transform.
- [ ] ifftn(a[, s, axes, norm])	Compute the N-dimensional inverse discrete Fourier Transform.

Real FFTs
---------

- [ ] rfft(a[, n, axis, norm])	Compute the one-dimensional discrete Fourier Transform for real input.
- [ ] irfft(a[, n, axis, norm])	Compute the inverse of the n-point DFT for real input.
- [ ] rfft2(a[, s, axes, norm])	Compute the 2-dimensional FFT of a real array.
- [ ] irfft2(a[, s, axes, norm])	Compute the 2-dimensional inverse FFT of a real array.
- [ ] rfftn(a[, s, axes, norm])	Compute the N-dimensional discrete Fourier Transform for real input.
- [ ] irfftn(a[, s, axes, norm])	Compute the inverse of the N-dimensional FFT of real input.

Hermitian FFTs
--------------

- [ ] hfft(a[, n, axis, norm])	Compute the FFT of a signal which has Hermitian symmetry (real spectrum).
- [ ] ihfft(a[, n, axis, norm])	Compute the inverse FFT of a signal which has Hermitian symmetry.

Helper routines
---------------

- [ ] fftfreq(n[, d])	Return the Discrete Fourier Transform sample frequencies.
- [ ] rfftfreq(n[, d])	Return the Discrete Fourier Transform sample frequencies (for usage with rfft, irfft).
- [ ] fftshift(x[, axes])	Shift the zero-frequency component to the center of the spectrum.
- [ ] ifftshift(x[, axes])	The inverse of fftshift.