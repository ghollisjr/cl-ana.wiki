The fit functionality in cl-ana is provided by GSL through GSLL; the added features are a simple but complete interface to nonlinear least squares fitting.

# Basic example:

As usual:

    (require 'cl-ana)
    (in-package :cl-ana)

Now we create a sample of data to fit:

    (defparameter *sample-data*
      (loop
        for i below 10
        collecting (cons i
                         (+ i
                            (alexandria:gaussian-random -3d0 3d0)))))

`*sample-data*` is thus an alist containing data which is linearly correlated, offset 0, slope 1.  Let's try a linear fit against the data:

    (fit *sample-data*
         #'polynomial
         (list 1 1))

The function `polynomial` evaluates to a polynomial of arbitrary order.  The order is inferred from the number of coefficients given as a list for the first argument; the coefficients are assumed to start from 0th order (i.e. constant term).  When used with `fit`, the initial parameter guess list is used to give the number of parameters `polynomial` (or whatever function you use) takes.  Thus, in this case 2 parameters means a linear function.

Calling `fit` yields 5 values, all described fully via `(describe #'fit)`.  The first value is the fitted function which has the fit parameters fixed to the best-fit results.  The initial parameter guess needs to be somewhat close to the actual best-fit values, though the fit algorithm is very robust.

# Custom fit functions

To define your own function for fitting, you must define a Lisp function which takes a parameter list as the first argument and then another single argument representing the independent data value from the data set.  This does not need to be a number, it can be anything at all.  The last constraint is that the function must return a double-float value; this is how the underlying algorithm works, but one can still fit vector-valued functions by way of returning the norm squared.

As a tip you can use lists/vectors to represent multidimensional independent variables; as long as the function you're trying to fit takes the parameter list, another single argument and returns a double-float value you're ok.

As an example:

    (defun sinusoidal-fit (params x)
      (destructuring-bind (A omega phi)
          params
        (* A
           (sin (+ (* omega x)
                   phi)))))

defines a sinusiodal fit function where the fit parameters are the amplitude, frequency, and phase shift in that order.  (This is actually already provided for you as `sinusoid`.)

One can also fit against histograms; in this case the independent value being passed to your fit function is the list of bin centers, and the dependent value is the bin value/count.

# Adding new types to be fitted against

Allowing `fit` to be used for your own custom object type is as simple as defining a method on `map->alist`, which simply returns an alist mapping independent values to dependent ones.  For histograms this is already provided in the manner described above.  `map->alist` is described fully via `(describe #'map->alist)`.

[Next: Plotting](https://github.com/ghollisjr/cl-ana/wiki/Plotting)