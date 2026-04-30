# Changelog  

## [Unreleased]  

## [1.1.0] - 2026-04-30  

### Fixed

  1. 🐛 Critical: d[i%1] → d[i&1] (_editdistance.cpp:90)

  i % 1 is always 0, so the early-termination check in edit_distancec_dp always read the base-case row
  instead of the current row. This caused eval_criterion to return false for equal strings with thr=0, and
  could silently give wrong results in general.

  2. 🐛 Type mismatch: ctypedef int int64_t removed (bycython.pyx)

  int is 32-bit but int64_t is 64-bit. This caused Cython to allocate 4 bytes per element instead of 8,
  mismatching the C++ side — a latent buffer-size bug and hash truncation on 64-bit Python. Fixed by
  importing int64_t from libc.stdint.

  3. 🐛 Malformed docstrings: """" → """ (__init__.py)

  Four leading quotes made docstrings contain a spurious " character. Also, distance_le_than's docstring
  wrongly said "alias to eval" instead of "alias to eval_criterion".

  --------------------------------------------------------------------------------------------------------

  Improvements

  4. Memory leak fix: try/finally in all three Cython functions (bycython.pyx)

  If hash() or indexing raises mid-loop, the first malloc'd buffer was leaked. All three functions now
  initialize pointers to NULL and free them in finally blocks (free(NULL) is safe per C standard).

  5. eval_dp exposed properly

  Added to bycython.pxd, __init__.pxd, imported and exported in __init__.py's __all__.

  6. Regression test added (test_editdistance.py)

  eval_criterion('abc', 'abc', 0) must return True — directly tests the i%1 bug


