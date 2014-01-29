Histograms support binned data analysis, at the moment with the restriction of fixed-width binning.  Histograms come in two basic types: contiguous and sparse.

* Contiguous histograms allocate enough space for every single bin possible.  This is efficient whenever there are almost no empty bins, but inefficient when there are plenty of empty bins.
* Sparse histograms are the opposite: they only allocate space for bins whenever there is data in the bin.  This makes sparse histograms slightly slower for accessing and performing various arithmetic operations but space-efficient when the binned data is sparse.

Histograms are created via the `make-contiguous-hist` and `make-sparse-hist` functions which take the same arguments.

# Example: Contiguous histogram

    (defparameter *contiguous-hist*
              (make-contiguous-hist
               '((:name "x" :low -3d0 :high 3d0 :nbins 100)
                 (:name "y" :low -5d0 :high 5d0 :nbins 100))
               :empty-bin-value 0d0
               :default-increment 1))

creates a 2-D contiguous histogram where the empty bins have the value 0d0 and inserting a value into the histogram defaults to adding 1 to the bin value.  It is important to give each dimension/axis all four properties (name, low, high, nbins).

To fill the histogram with data, we use `hist-insert`:

    (loop
      for i below 100000
      do (hist-insert *contiguous-hist*
                      (list (alexandria:gaussian-random -3d0 3d0)
                            (alexandria:gaussian-random -5d0 5d0))))

To see the contents of the histogram you have two choices: `hist-bin-values` and `map->alist`.  (Though in this case 10,000 bins may be a bit too much to take in; feel free to try though.)  `hist-bin-values` returns each bin as a list starting with the bin count/value and followed by the bin centers for each dimension (i.e. the coordinates for the bin centers).  `map->alist` is a generic function for converting things which act like mathematical mappings into an alist mapping the independent values to the dependent ones.  In the case of histograms, this means mapping the bin centers as a list to the bin count.

# Projection & integration

Histograms support integration over one or more axes/subranges of axes as well as projection onto some of the histogram's dimensions.  For our example histogram, it has two dimensions "x" and "y", so let's project the histogram onto the "x" axis:

    (defparameter *x-contiguous-hist*
      (hist-project *contiguous-hist* "x"))

`hist-project` takes the histogram first and the rest of the arguments being the dimensions to project the histogram onto.  The order of the dimensions is significant, i.e. it is possible to rearrange the histogram dimensions using projection (even when you project the histogram onto the same number of dimensions it already had).

We can also integrate over a portion of an axis; let's integrate over the "y" axis between -3 and 3:

    (defparameter *y-subrange-hist*
      (hist-integrate *contiguous-hist* (list "y" -3d0 3d0)))

When choosing a subrange to integrate on you give the axis name, the lower bound, and the upper bound as a list in that order.  If you wish to integrate over the entire allowed range on the axis, simply give the name of the axis.  `hist-integrate` also takes any number of axes to integrate over.  Note that projection does not support subranges, though you can achieve the same effect by combining projection with `hist-filter` described below.

Also: If you integrate over the entire dimensionality of the histogram, the result will be the total integral of the histogram.  This value is also available via the `hist-total-integral` function, and provides a way to see how many samples your histogram contains.

# Functional interface: `map` and `filter`

As histograms are really a collection of values, it makes sense to define `map`, `filter`, and `fold/reduce` for them.  In this case it seemed most common that `reduce` would result in something that's not a histogram, and it is easy to use the already provided function `reduce` by calling `hist-bin-values` or `map->alist` on the histogram first.  For `map` and `filter` it seemed most likely to want to return another histogram, so I've provided these in the form of `hist-map` and `hist-filter`.

`hist-map` takes a function and the histogram as its arguments.  The mapped function should take as the first argument the bin count/value and the rest the dimension names as (lispified) keyword arguments.  The function is assumed to have the following return value convention: `nil` means that the bin value in the resulting histogram should be empty, non-nil means the bin value should be the return value of the function.

## Example:

We can achieve the same effect of integration over a subrange by first filtering based on the subrange and then integrating/projecting:

    (defparameter *y-subrange-hist*
      (hist-integrate (hist-filter (lambda (count &key y &allow-other-keys)
                                     (< -3d0 y 3d0))
                                   *contiguous-hist*)
                      "y"))

Notice the use of `&allow-other-keys` here.  For histograms with many axes this saves you the trouble of including the ones you don't care about.  This example results in the same histogram as done originally via integration over a subrange (though slightly less efficient for contiguous histograms).

# Plotting sneak peek

We'll cover plotting, fitting, etc. later, but as a demo,

    (quick-draw *contiguous-hist*)

shows the way 2-D histograms are plotted.

# Loading/saving histograms with files

Histograms can be written-to and read-from hdf-files via `write-histogram` and `read-histogram`.

As an example of writing a histogram `hist` to hdf-file `file` to path in the file `path`:

    (write-histogram hist file path)

And reading:

    (read-histogram file path)

The only difference being that `write-histogram` needs the histogram as an argument.  Note that the path has to be already available in the hdf-file; you can use `hdf-mkgroup` to create groups within an hdf-file.

# Arithmetic

Arithmetic functions are defined only for contiguous histograms at the moment; this may change in the near future.  Addition, subtraction, multiplication, and division are defined as per the `generic-math` facilities.  Thus you just use the functions `+`, `-`, `*`, `/`, etc. as you would for anything else.

# Planned operations

To support more complicated techniques more conveniently, I'm planning operations such as splitting a histogram into a list of histograms based on the content of the histogram.  This sort of technique combined with `tensor-map` (basically just recursive mapping) could allow for nested splittings to be easily handled, though this is still in the works; I'll update the wiki when appropriate.

[Next: Fitting](http://github.com/ghollisjr/cl-ana/wiki/Fitting)