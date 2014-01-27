Histograms support binned data analysis, at the moment with the restriction of fixed-width binning.  Histograms come in two basic types: contiguous and sparse.

* Contiguous histograms allocate enough space for every single bin possible.  This is efficient whenever there are almost no empty bins, but inefficient when there are plenty of empty bins.
* Sparse histograms are the opposite: they only allocate space for bins whenever there is data in the bin.  This makes sparse histograms slightly slower for accessing and performing various arithmetic operations but space-efficient when the binned data is sparse.

Histograms are created via the `make-contiguous-hist` and `make-sparse-hist` functions which take the same arguments.  For example:

    (defparameter *contiguous-hist*
              (make-contiguous-hist
               '((:name "x" :low -3d0 :high 3d0 :nbins 100)
                 (:name "y" :low -5d0 :high 5d0 :nbins 100))
               :empty-bin-value 0d0
               :default-increment 1))

creates a 2-D contiguous histogram where the empty bins have the value 0d0 and inserting a value into the histogram defaults to adding 1 to the bin value.  (To allow error bars in the bin values, set `:empty-bin-value` to `#e(0 0)` and `:default-increment` to `#e(1 1)`.)

To fill the histogram with data, we use `hist-insert`:

    (loop
      for i below 100000
      do (hist-insert *contiguous-hist*
                      (list (alexandria:gaussian-random -3d0 3d0)
                            (alexandria:gaussian-random -5d0 5d0))))

The function `hist-bin-values` returns a list of lists wherein the first element is the bin value/count and the rest of the elements are the bin centers along each dimension.  For some purposes it is more convenient to return an alist mapping the bin centers as a list to the bin value for that bin; to do this use the `map->alist` function.  (`map->alist` is a generic function useful for allowing fitting among other things.)

We'll cover plotting, fitting, etc. later, but as a demo,

    (quick-draw *contiguous-hist*)

shows the way 2-D histograms are plotted.

Arithmetic functions are defined only for contiguous histograms at the moment; this may change in the near future.  Addition, subtraction, multiplication, and division are defined.

Also, functional access to histograms is provided via `hist-map` and `hist-filter`.

`hist-map` is the basis for `hist-filter` and also allows for reduction.  `hist-map` takes as arguments a mapping function and the histogram.  The mapping function is applied to each bin (value and center), and should take as the first argument the bin value/count and the rest being the bin center values.  The return value of the mapping function is filled into the resulting histogram when non-nil, otherwise nothing is filled for that bin.  The return value of `hist-map` is a new histogram with the mapped values as the bin values.

`hist-filter` takes the same arguments, but the return value is only checked to see if it is non-nil; if so the bin value is kept in the new histogram.

Reduction can be accomplished by using a closure and always returning nil from the mapped function.