To remedy the situation of non-extensible math operators in Common Lisp, generic-math provides its own versions of almost all of the standard LISP math functions/macros.  (If the idea seems to be general, that's the rule for inclusion.)

generic-math is used as the framework for tensor, error-propogation, quantity, and histogram as well as being implicitly used in all other parts of cl-ana.

# Survey of extensions to LISP's math
* **tensor**: Allows sequences/nested sequences to be treated as tensors (multi-indexed arrays).  Thus things like `(+ (list 2 3 4) 5)` evaluate to `(7 8 9)`.  Also provides `tensor-contract` which is a generalization of the dot product for vectors & matrix multiplication.
* **error-propogation**: Automatically propogates gaussian errors during arithmetic via `err-num` type.  Useful for scientific computing.  The reader macro `#e(...)` allows direct printing/reading of error-nums.
* **quantity**: Allows mathematical treatment of values with units.  Comes with lots of common units and physical constants already defined; also provides a framework for defining new units.  Keyword symbols are used to denote units so it is easy to define constants (e.g. speed of light -> `(* 299792458 (/ :meter :second))`)
* **histogram**: As covered in the section on histograms, arithmetic with (just contiguous ATM) histograms is provided with the `+`, `-`, `*`, and `/` functions.