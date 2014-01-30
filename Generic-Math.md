To remedy the situation of non-extensible math operators in Common Lisp, generic-math provides its own versions of almost all of the standard LISP math functions/macros.  (If the idea seems to be general, that's the rule for inclusion.)

generic-math is used as the framework for tensor, error-propogation, quantity, and histogram as well as being implicitly used in all other parts of cl-ana.

# Survey of extensions to LISP's math
* **tensor**: Allows sequences/nested sequences to be treated as tensors (multi-indexed arrays).  Thus things like `(+ (list 2 3 4) 5)` evaluate to `(7 8 9)`.  Also provides `tensor-contract` which is a generalization of the dot product for vectors & matrix multiplication.
* **error-propogation**: Automatically propogates gaussian errors during arithmetic via `err-num` type.  Useful for scientific computing.  The reader macro `#e(...)` allows direct printing/reading of error-nums.
* **quantity**: Allows mathematical treatment of values with units.  Comes with lots of common units and physical constants already defined; also provides a framework for defining new units.  Keyword symbols are used to denote units so it is easy to define constants (e.g. speed of light -> `(* 299792458 (/ :meter :second))`)
* **histogram**: As covered in the section on histograms, arithmetic with (just contiguous ATM) histograms is provided with the `+`, `-`, `*`, and `/` functions.

# Tensors

Tensor may not be the best name for these objects as there is no built-in concept of covariance/contravariance, but this can be added by the user manually.  There are two ways to create tensor objects:

1. Use LISP sequences/nested sequences directly, i.e. `'((1 2) (3 4))` is a 4x4 tensor.
2. Use `make-tensor` to automatically create the sequence/nested sequence.

Since the first choice is straight forward, we'll show an example of `make-tensor`:

    (defparameter *tensor*
      (make-tensor (list 5 5 5)
                   :type 'vector
                   :initial-element 0d0))

The keyword arguments `:type` and `:initial-element` come by default with the arguments given in the example.  `make-tensor` creates tensors with the same sequence type used at every level; `:type` selects what this sequence type should be.  `:initial-element` is the default fill value for elements of the tensor.

Tensors have all available generic math functions defined for them automatically as long as the tensor sublibrary is loaded prior to defining the functions with `defmath`.  This also goes for any of your own functions defined with `defmath`; just make sure you load tensor after defining them and they are added automatically.  The default behavior for these methods is to apply them element-wise, and treat non-tensor values as a tensor of the same structure as yours but where each element has the same value.

For example:

    (+ (list 1 2 3 4) 1)
    ==> (2 3 4 5)

This can eliminate the need for looping/mapping over sequences quite often.  As a more exotic example:

    (+ '((1 2) (3 4))
       '(1 2 3))
    ==> 