Ndarray
=======

https://docs.scipy.org/doc/numpy/reference/arrays.ndarray.html

Memory layout
-------------

The following attributes contain information about the memory layout of the array:

- [ ] ndarray.flags	Information about the memory layout of the array.
- [x] ndarray.shape	Tuple of array dimensions. `shape`
- [ ] ndarray.strides	Tuple of bytes to step in each dimension when traversing an array.
- [x] ndarray.ndim	Number of array dimensions.
`N`
- [ ] ndarray.data	Python buffer object pointing to the start of the array’s data.
- [x] ndarray.size	Number of elements in the array.
`elementsCount`
- [ ] ndarray.itemsize	Length of one array element in bytes.
- [ ] ndarray.nbytes	Total bytes consumed by the elements of the array.
- [ ] ndarray.base	Base object if memory is from some other object.

Other attributes
----------------

- [ ] ndarray.T	Same as self.transpose(), except that self is returned if self.ndim < 2.
- [ ] ndarray.real	The real part of the array.
- [ ] ndarray.imag	The imaginary part of the array.
- [ ] ndarray.flat	A 1-D iterator over the array.
- [ ] ndarray.ctypes	An object to simplify the interaction of the array with the ctypes module.

Array conversion
----------------

- [ ] ndarray.item(*args)	Copy an element of an array to a standard Python scalar and return it.
- [ ] ndarray.tolist()	Return the array as a (possibly nested) list.
- [ ] ndarray.itemset(*args)	Insert scalar into an array (scalar is cast to array’s dtype, if possible) There must be at least 1 argument, and define the last argument as item.
- [ ] ndarray.tostring([order])	Construct Python bytes containing the raw data bytes in the array.
- [ ] ndarray.tobytes([order])	Construct Python bytes containing the raw data bytes in the array.
- [ ] ndarray.tofile(fid[, sep, format])	Write array to a file as text or binary (default).
- [ ] ndarray.dump(file)	Dump a pickle of the array to the specified file.
- [ ] ndarray.dumps()	Returns the pickle of the array as a string.
- [ ] ndarray.astype(dtype[, order, casting, ...])	Copy of the array, cast to a specified type.
- [ ] ndarray.byteswap(inplace)	Swap the bytes of the array elements Toggle between low-endian and big-endian data representation by returning a byteswapped array, optionally swapped in-place.
- [ ] ndarray.copy([order])	Return a copy of the array.
- [ ] ndarray.view([dtype, type])	New view of array with the same data.
- [ ] ndarray.getfield(dtype[, offset])	Returns a field of the given array as a certain type.
- [ ] ndarray.setflags([write, align, uic])	Set array flags WRITEABLE, ALIGNED, and UPDATEIFCOPY, respectively.
- [ ] ndarray.fill(value)	Fill the array with a scalar value.

Shape manipulation
------------------

For reshape, resize, and transpose, the single tuple argument may be replaced with n integers which will be interpreted as an n-tuple.

- [x] ndarray.reshape(shape[, order])	Returns an array containing the same data with a new shape.
`save.sliced`
- [x] ndarray.resize(new_shape[, refcheck])	Change shape and size of array in-place.
`reshape`
- [x] ndarray.transpose(*axes)	Returns a view of the array with axes transposed.
`transposed`
- [x] ndarray.swapaxes(axis1, axis2)	Return a view of the array with axis1 and axis2 interchanged.
`swapped`
- [x] ndarray.flatten([order])	Return a copy of the array collapsed into one dimension.
`byElement`
- [x] ndarray.ravel([order])	Return a flattened array.
`everted`
- [ ] ndarray.squeeze([axis])	Remove single-dimensional entries from the shape of a.

Item selection and manipulation
-------------------------------

For array methods that take an axis keyword, it defaults to None. If axis is None, then the array is treated as a 1-D array. Any other value for axis represents the dimension along which the operation should proceed.

- [ ] ndarray.take(indices[, axis, out, mode])	Return an array formed from the elements of a at the given indices.
- [ ] ndarray.put(indices, values[, mode])	Set a.flat[n] = values[n] for all n in indices.
- [ ] ndarray.repeat(repeats[, axis])	Repeat elements of an array.
- [ ] ndarray.choose(choices[, out, mode])	Use an index array to construct a new array from a set of choices.
- [ ] ndarray.sort([axis, kind, order])	Sort an array, in-place.
- [ ] ndarray.argsort([axis, kind, order])	Returns the indices that would sort this array.
- [ ] ndarray.partition(kth[, axis, kind, order])	Rearranges the elements in the array in such a way that value of the element in kth position is in the position it would be in a sorted array.
- [ ] ndarray.argpartition(kth[, axis, kind, order])	Returns the indices that would partition this array.
- [ ] ndarray.searchsorted(v[, side, sorter])	Find indices where elements of v should be inserted in a to maintain order.
- [ ] ndarray.nonzero()	Return the indices of the elements that are non-zero.
- [ ] ndarray.compress(condition[, axis, out])	Return selected slices of this array along given axis.
- [ ] ndarray.diagonal([offset, axis1, axis2])	Return specified diagonals.

Calculation
-----------


- [ ] ndarray.argmax([axis, out])	Return indices of the maximum values along the given axis.
- [ ] ndarray.min([axis, out, keepdims])	Return the minimum along a given axis.
- [ ] ndarray.argmin([axis, out])	Return indices of the minimum values along the given axis of a.
- [ ] ndarray.ptp([axis, out])	Peak to peak (maximum - minimum) value along a given axis.
- [ ] ndarray.clip([min, max, out])	Return an array whose values are limited to [min, max].
- [ ] ndarray.conj()	Complex-conjugate all elements.
- [ ] ndarray.round([decimals, out])	Return a with each element rounded to the given number of decimals.
- [ ] ndarray.trace([offset, axis1, axis2, dtype, out])	Return the sum along diagonals of the array.
- [ ] ndarray.sum([axis, dtype, out, keepdims])	Return the sum of the array elements over the given axis.
- [ ] ndarray.cumsum([axis, dtype, out])	Return the cumulative sum of the elements along the given axis.
- [ ] ndarray.mean([axis, dtype, out, keepdims])	Returns the average of the array elements along given axis.
- [ ] ndarray.var([axis, dtype, out, ddof, keepdims])	Returns the variance of the array elements, along given axis.
- [ ] ndarray.std([axis, dtype, out, ddof, keepdims])	Returns the standard deviation of the array elements along given axis.
- [ ] ndarray.prod([axis, dtype, out, keepdims])	Return the product of the array elements over the given axis Refer to numpy.prod for full documentation.
- [ ] ndarray.cumprod([axis, dtype, out])	Return the cumulative product of the elements along the given axis.
- [ ] ndarray.all([axis, out, keepdims])	Returns True if all elements evaluate to True.
- [ ] ndarray.any([axis, out, keepdims])	Returns True if any of the elements of a evaluate to True.