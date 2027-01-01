RELEASE_TYPE: patch

:func:`~hypothesis.extra.numpy.arrays` now rejects fill values that would lose
trailing nulls in unsized string arrays, and NumPy integers that would silently
lose precision in floating-point or complex arrays.

Thanks to Iliya Romm for this fix!
