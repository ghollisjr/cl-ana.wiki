DOP with cl-ana is especially useful when working on large projects; my personal use case has been particle physics data analysis, which requires both large datasets and large numbers of intermediate results for quality control and exploration of methods and data selection.  I've modelled the following problem on my personal experiences so that the advantages and potential disadvantages of DOP as I see them can be best displayed.

# Setting Up DOP

For ease of use, this example will use the `:cl-ana` package:

    (require 'cl-ana)
    (in-package :cl-ana)

(If your Lisp implementation needs additional settings to load cl-ana, then by all means use them instead of `(require 'cl-ana)` above; this is how it works with properly configured SBCL.)

All DOP code belongs to a _project_.  Each project is defined by the `defproject` macro:

    (defproject large-example "/home/user/dop-large-example/logged-results"
      (list #'macrotrans #'branchtrans #'tabletrans #'progresstrans)
      (fixed-cache 5))

This would define a project called `large-example` which would have all results stored under the "/home/user/dop-large-example/logged-results" directory, which would be created if it does not already exist.  The transformation pipeline is a list of functions into which the project's target recipe table is fed into in the order they occur, and the result of each function is fed into the next, yielding the final target table to be computed.  This example uses

1. `macrotrans`: Enables special macros defined by `define-res-macro` which are expanded after compile time unlike ordinary macros.  These "res-macros" are needed to allow further transformations to work properly, especially `tabletrans`.  `macrotrans` must always be placed before `tabletrans` whenever it is used, and should generally be placed at the start of the pipeline unless you can find a good reason to do otherwise.
2. `branchtrans`: Enables branching computations.  Branching computations are implicitly parallel (as seen by other transformations, not by the CPU yet), meaning that different versions of results can be calculated and kept separate from each other without the user needing to explicitly manage them with e.g. a hash-table or otherwise.  At the moment, the different settings to branch on must be known outside of the DOP system, though it may be possible to remove this limitation in the future.  It's generally useful for exploring settings or different methods.
3. `tabletrans`: `tabletrans` is a killer-feature of cl-ana's DOP in my humble opinion, as it provides heavy optimizations for looping over tabular data which allow separate definition of results to be computed in single passes and easy definitions of subsets of data, all while minimizing the number of passes executed over source data (large-data optimization).
4. `progresstrans`: Basic transformation which prints the progress of the computation to standard output so that you can see what's happening.

These are what I consider to be the most useful transformations provided with cl-ana, although others are provided by `cl-ana.makeres`.  (In the [next pages](https://github.com/ghollisjr/cl-ana/wiki/Creating-Your-Own-Language) I describe how to define your own transformations, and describe a few transformations I personally experimented with and used successfully for my own data analysis.)  The caching algorithm is the last required argument, and controls the way in which results are shifted between disk and memory.  Without caching, mid to large sized projects can consume memory from even the best-equipped PCs.  There are two caching options provided with `cl-ana.makeres`: `open-cache` for no caching, and `fixed-cache` for only allowing a fixed number of targets to be kept in memory.  (`singleton-cache` is just a special-case of `fixed-cache` which I left in the code for future reference.)  There is no way currently to control for amount of memory used directly, but as a matter of practicality `fixed-cache` with a reasonable number of targets tends to be good enough.

Next are settings for `tabletrans`:

    (ensure-table-binding-ops)
    (ensure-table-op-expanders)
    (setf *print-progress* 10000)

The `ensure-*` functions are necessary to tell `macrotrans` about the operators used by `tabletrans`, and `*print-progress*` tells `tabletrans` to print the progress over each table pass every 10 rows.  As an optional but often useful feature, I often include the following function in my project definition code:

    (defun project-graph->png ()
      (dot->png (dot-compile "/home/user/dop-large-example/graph.dot"
                             :if-exists :supersede)
                "/home/user/dop-large-example/graph.png"))

This function generates a PNG image of your project's dependency graph at "/home/user/dop-large-example/graph.png" and a corresponding ASCII .dot description file, provided you have [graphviz](http://www.graphviz.org/) installed.  Though not technically necessary, having the ability to visualize your entire project can be useful, not only for your own understanding but also for finding bugs.  Images generated by this function are placed sporadically throughout this tutorial for aid in visualizing the project.

## Optional: Setting up Emacs

I cannot recommend the combination of Emacs+SLIME for a Lisp environment highly enough.  cl-ana comes with Emacs Lisp files for adding useful functions and keyboard shortcuts.  To enable these features, add this to your ~/.emacs file:

    ;; cl-ana settings:
    (add-to-list 'load-path "/path/to/cl-ana/emacs-lisp")
    (load "cl-ana.el")

adjusting the path appropriately.  The keyboard shortcuts enabled are on the function keys, and are

* **F5**: Propogate changes and recalculate.  Runs `(makeres-propogate!)` followed by `(makeres)` in the REPL.
* **F6**: Require system and use package with analogous name.  Package must have same symbol as ASDF system.
* **F7**: Save snapshot of current project logged results.
* **F8**: Load logged results from disk.  This only loads the current result log; checking out a snapshot potentially overwrites results, so an automatic function is not included for safety.

Combining these shortcuts with those enabled by SLIME makes working with cl-ana's DOP much more efficient than typing everything into the REPL manually.

# Source data

Both for ease of distribution and for showing how to use the bootstrapping functionality of cl-ana.makeres-table, source data will be generated.  First we can create a target controlling how much data to generate:

    ;; Number of rows in the dataset
    (defres (dataset nrows) 1000000)

To make this a non-trivial example, we'll explore a signal-background problem in which we use known properties of signal and/or background to clean-up a distribution.  Since we're generating the background, we can control the ratio:

    ;; Background contamination (background/(background + signal))
    (defres background-ratio 0.5)
    (defres (background nrows)
      (floor (* (res (dataset nrows))
                (res background-ratio))))
    (defres (signal nrows)
      (- (res (dataset nrows))
         (res (background nrows))))

Sweeping this from 0 to 1 would go from pure signal to pure background.  We'll use 2-D signal and background data with fields `X` and `Y`, and assume we are interested in the `X` distribution of the signal.  For simplicity, Gaussian distributions will be used for the `X` distribution with a shared mean of 0, which leaves their sigmas as variables:

    ;; X-sigmas
    (defres (signal x-sigma)
      1d0)
    (defres (background x-sigma)
      3d0)

So that we can attempt to separate signal from background, we will use the following model: `y = a*x + b` where `b` is another gaussian-distributed quantity and `a` is a slope; `a` and `b` are different for signal and background:

    ;; Y slopes and offsets
    (defres (signal slope)
      0.2)
    (defres (signal offset mean)
      5d0)
    (defres (signal offset sigma)
      0.5d0)
    
    (defres (background slope)
      -0.2)
    (defres (background offset mean)
      0d0)
    (defres (background offset sigma)
      1d0)

With these settings, it's possible to create the dataset:

    ;; Source data bootstrap
    (defres bootstrap
      (with-open-hdf-file (file (work-path "data.h5")
                                :direction :output
                                :if-exists :supersede
                                :if-does-not-exist :create)
        (let ((tab (create-hdf-table file
                                     "/table"
                                     '(("X" . :double)
                                       ("Y" . :double)))))
          ;; Signal
          (loop
             for i below (res (signal nrows))
             do
               (let* ((x (* (res (signal x sigma))
                            (alexandria:gaussian-random -5d0 5d0)))
                      (b (+ (* (res (signal offset sigma))
                               (alexandria:gaussian-random -5d0 5d0))
                            (res (signal offset mean))))
                      (y (+ (* (res (signal slope)) x)
                            b)))
                 (table-push-fields tab
                   x
                   y)))
          ;; Background
          (loop
             for i below (res (background nrows))
             do
               (let* ((x (* (res (background x sigma))
                            (alexandria:gaussian-random -5d0 5d0)))
                      (b (+ (* (res (background offset sigma))
                               (alexandria:gaussian-random -5d0 5d0))
                            (res (background offset mean))))
                      (y (+ (* (res (background slope)) x)
                            b)))
                 (table-push-fields tab
                   x
                   y)))
          (table-close tab))))

# Analyzing the dataset

With the dataset available, a source table can be created:
    
    ;; Source data
    (defres src
      (srctab (hdf-chain-opener (list (work-path "data.h5")))
              (res bootstrap)))

The `srctab` operator creates a source table object and takes two arguments: a table opener function and a bootstrap form.  There are various table openers available with cl-ana for working with CSV, HDF5, ntuples and plist tables.  In this case we use the `hdf-chain-opener` which needs to know the list of source files and optionally the HDF5 group for the table (default is fine since we used "/table" earlier).  Since we've generated the data by hand, we can supply the bootstrap target to the bootstrap argument.  In general, the bootstrap argument is never evaluated but allows you to specify additional dependencies for the source data.

At this point we can create a histogram of the background-contaminated `X` distribution

    ;; contaminated X histogram
    (defres (src x hist)
      (dotab (res src)
          ((hist (make-shist '((:name "X" :low -9d0 :high 9d0 :nbins 100)))))
          hist
        (hins hist (list (field x)))))

The `dotab` operator takes as arguments

1. The source table
2. A list of initialization forms with a `let*`-like syntax
3. A result form
4. A body to be evaluated once per row in the source table

The initialization forms are evaluated prior to looping over the source table and obey `let*` binding rules so that bindings can refer to each other.  The result form can refer to any initialization bindings as well as other targets, etc.  The body form in this case simply inserts the `X` field into the histogram.

We can also plot this result

    (defres (plot (src x hist))
      (draw
       (page (list
              (plot2d (list
                       (line (res (src x hist))
                             :style "boxes"
                             :color "red"
                             :fill-style "solid"
                             :fill-density 0.3
                             :title "Contaminated X Distribution"))
                      :x-title "X"
                      :y-title "Count"))
             :output (work-path "plots/src/x-hist.png")
             :terminal (png-term))))

which looks like

![Contaminated X Distribution](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/src/x-hist.png)

## Model Fitting

There are multiple approaches at this point for extracting the signal.  Without knowing about the `Y` behavior, we could try fitting the data with an insightful model:

    ;; Model fitting:
    
    (defun model (params x)
      (destructuring-bind (sigA sigMu sigSigma bacA bacMu bacSigma)
          params
        (+ (gaussian (list sigA sigMu sigSigma) x)
           (gaussian (list bacA bacMu bacSigma) x))))
    
    (defres (model fit-results)
      (let* ((hist (res (src x hist)))
             (peak (maximum (cdrs (map->alist hist)))))
        (rest
         (multiple-value-list
          (fit (res (src x hist))
               #'model
               (list
                ;; Signal guess parameters
                (gauss-amp (* 0.5 peak)
                           1d0)
                0d0
                1d0
                ;; Background guess parameters
                (gauss-amp (* 0.5 peak)
                           1d0)
                0d0
                3d0))))))
    (defres (model fit-params)
      (first (res (model fit-results))))
    (defres (model fit)
      (let ((params (res (model fit-params))))
        (lambda (x)
          (model params x))))
    
    ;; Signal fit
    (defres (model signal fit-params)
      (subseq (res (model fit-params))
              0 3))
    (defres (model signal fit)
      (let ((params (res (model signal fit-params))))
        (lambda (x)
          (gaussian params x))))
    
    ;; Background fit
    (defres (model background fit-params)
      (subseq (res (model fit-params))
              3))
    (defres (model background fit)
      (let ((params (res (model background fit-params))))
        (lambda (x)
          (gaussian params x))))

along with a plot:

    ;; Model plot:
    
    (defres (plot (model signal background))
      (let* ((hist (res (src x hist)))
             (hist-alist (map->alist hist))
             (xmin (minimum (cars hist-alist)))
             (xmax (maximum (cars hist-alist)))
             (ymax (maximum (cdrs hist-alist)))
             (model (res (model fit)))
             (signal (res (model signal fit)))
             (signal-params (res (model signal fit-params)))
             (background (res (model background fit)))
             (background-params (res (model background fit-params))))
        (draw
         (page (list
                (plot2d (list
                         (line hist
                               :style "boxes"
                               :fill-style "solid"
                               :fill-density 0.3
                               :color "red"
                               :title "Contaminated X Distribution")
                         (line model
                               :sampling (list :nsamples 1000
                                               :low xmin
                                               :high xmax)
                               :style "lines"
                               :color "black"
                               :line-width 2
                               :title "Model Signal+Background")
                         (line signal
                               :sampling (list :nsamples 1000
                                               :low xmin
                                               :high xmax)
                               :style "lines"
                               :color "blue"
                               :line-width 2
                               :title (format nil
                                              "Signal (A=~,2e,mu=~,2e,sigma=~,2e)"
                                              (first signal-params)
                                              (second signal-params)
                                              (third signal-params)))
                         (line background
                               :sampling (list :nsamples 1000
                                               :low xmin
                                               :high xmax)
                               :style "lines"
                               :color "green"
                               :line-width 2
                               :title (format nil
                                              "Background (A=~,2e,mu=~,2e,sigma=~,2e)"
                                              (first background-params)
                                              (second background-params)
                                              (third background-params))))
                        :x-title "X"
                        :y-title "Count"
                        :y-range (cons 0 (* 1.2 ymax))))
               :output (work-path "plots/model.png")
               :terminal (png-term)))))

which looks like:

![Model Signal Extraction](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/model.png)

As can be seen, fitting with a model does a fairly good job of extracting the distribution due to the simplicity of the dataset and our knowledge of its behavior.  At this point it might be useful to view our project graphically using the `project-graph->png` function defined earlier.  Due to the number of targets, it is not easy to view on the webpage, so below is a plot of our project without the bootstrapping result targets:

![Project Graph 1](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/graph1.png)

## Cut on Y

If there were more dimensions to the data, or if the error in the model fit is intolerable, then fitting with the model would not be enough to separate the signal from the background.  We therefore should take advantage of the 2-D nature of the data and investigate correlations.  We can do this via a 2-D histogram:

    (defres (src x-y hist)
      (dotab (res src)
          ((hist (make-shist '((:name "X" :low -9d0 :high 9d0 :nbins 100)
                               (:name "Y" :low -5d0 :high 8d0 :nbins 100)))))
          hist
        (hins hist (list (field x)
                         (field y)))))
    
    ;; plot
    (defres (plot (src x-y hist))
      (let* ((hist (res (src x-y hist))))
        (draw
         (page (list
                (plot2d (list
                         (line hist))
                        :title "X-Y Distribution"
                        :x-title "X"
                        :y-title "Y"))
               :output (work-path "plots/src/x-y-hist.jpg")
               :terminal (jpeg-term)))))

where the plot looks like

![Contaminated X-Y Distribution](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/src/x-y-hist.jpg)

(Here a JPEG image was used instead of PNG due to colorboxes not being plotted correctly in PNG terminals on some systems.)  Assuming we are aware of the difference in `Y`-`X` slopes between signal and background, this plot allows us to recognize the upper part of the distribution as signal and the rest as background, although there is a shared region where it is still impossible to distinguish signal from background.  Assuming we would be able to correct for lost signal later, we could remove background contamination by selecting events around what appears to be the signal distribution by fitting `X`-slices of the distribution.  We get the `X`-slices by

    (defres (y-cut slices)
      (hslice (res (src x-y hist))
              "X"))

which returns a hash-table mapping from the `X` value to a slice of the full 2-D histogram for just that `X` value.  The rest of the fitting targets are fairly self-explanatory:

    (defres (y-cut x-range)
      (cons -2 2))
    
    (defres (y-cut y-range)
      (cons 3 8))
    
    (defres (y-cut slices filtered)
      (let* ((slices (res (y-cut slices)))
             (x-range (res (y-cut x-range)))
             (y-range (res (y-cut y-range)))
             (result (make-hash-table :test 'equal)))
        (loop
         for key being the hash-keys in slices
         for h being the hash-values in slices
         when (<= (car x-range)
                  (first key)
                  (cdr x-range))
         do (setf (gethash key result)
                  (hist-filter (lambda (count &key y)
                                 (<= (car y-range)
                                     y
                                     (cdr y-range)))
                               h)))
        result))
    
    (defres (y-cut fit-results)
      (let* ((filtered (res (y-cut slices filtered)))
             (result (make-hash-table :test 'equal)))
        (loop
         for key being the hash-keys in filtered
         for h being the hash-values in filtered
         do
         (let* ((alist (map->alist h))
                (peak (maximum alist :key #'car))
                (xpeak (car peak))
                (ypeak (cdr peak)))
           (setf (gethash key result)
                 (rest
                  (multiple-value-list
                   (fit h
                        #'gaussian
                        (list (gauss-amp ypeak 0.5d0)
                              xpeak
                              0.5d0)))))))
        result))
    
    (defres (y-cut fit-params)
      (let* ((fit-results (res (y-cut fit-results)))
             (result (make-hash-table :test 'equal)))
        (loop
         for key being the hash-keys in fit-results
         for fr being the hash-values in fit-results
         do (setf (gethash key result)
                  (first fr)))
        result))
    
    (defres (y-cut fits)
      (let* ((fit-params (res (y-cut fit-params)))
             (result (make-hash-table :test 'equal)))
        (loop
         for key being the hash-keys in fit-params
         for fp being the hash-values in fit-params
         do (setf (gethash key result)
                  (let ((pars (copy-list fp)))
                    (lambda (x)
                      (gaussian pars x)))))
        result))
    (logres-ignore (y-cut fits))

Here a new macro is introduced, `logres-ignore`.  `logres-ignore` tells cl-ana not to log a target.  The reasons to do this range from easily-computed targets that shouldn't take up disk space to, as is the case above, a target which contains functions.  Attempting to save a target which contains functions will not necessarily cause problems, but for style and to prevent warnings it is a good idea to ignore targets containing functions.  Now we can plot the fits to the slices:

    ;; Plot of slice fits:
    (defres (plot (y-cut slice fits))
      (let* ((filtered (res (y-cut slices filtered)))
             (fits (res (y-cut fits)))
             (fit-params (res (y-cut fit-params))))
        (loop
         for key being the hash-keys in filtered
         for h being the hash-values in filtered
         do (let* ((x (first key))
                   (alist (map->alist h))
                   (xmin (minimum (cars alist)))
                   (xmax (maximum (cars alist)))
                   (ymax (maximum (cdrs alist)))
                   (fit (gethash key fits))
                   (params (gethash key fit-params))
                   (A (first params))
                   (mu (second params))
                   (sigma (third params)))
              (draw
               (page (list
                      (plot2d (list
                               (line h
                                     :title "Y Distribution"
                                     :color "red"
                                     :style "boxes"
                                     :fill-style "solid"
                                     :fill-density 0.3)
                               (line fit
                                     :title
                                     (format nil
                                             "Gaussian Fit (A=~,2e,mu=~,2e,sigma=~,2e)"
                                             A mu sigma)
                                     :sampling (list :nsamples 1000
                                                     :low xmin
                                                     :high xmax)
                                     :color "black"
                                     :style "lines"
                                     :line-width 2))
                              :title (format nil "Y Slice Fit for X=~,2e"
                                             x)
                              :x-title "Y"
                              :x-range (cons xmin xmax)
                              :y-title "count"
                              :y-range (cons 0 (* 1.2 ymax))))
                     :output (work-path "plots/y-cut/slices/X_~,4f.jpg" x)
                     :terminal (jpeg-term)))))))

And an example of such a fit:

![Y-cut Slice Example](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/y-cut_example_X_0.9900.jpg)

Now there is a question of how tight to perform the cut, and this is where `branchtrans` comes in handy.  We can choose various multiples of the sigma from each slice's fit to use for cutting, and even develop the rest of the analysis using each possibility, picking whichever seems most reasonable at the end of the analysis.  To start we have to define a non-target variable:

    (defres (branching y-cut-nsigmas)
      (branch (range 1 3 1)))
    ==> (1 2 3)

We can now create alist maps from `X` to the lower and upper bounds:

    (defres (branching y-cut lower-bounds)
      (branch (res (branching y-cut-nsigmas))
              (let ((fit-params (res (y-cut fit-params))))
    
                (sort (loop
                         for key being the hash-keys in fit-params
                         for fp being the hash-values in fit-params
                         collecting
                           (let ((mu (second fp))
                                 (sigma (third fp)))
                             (cons (first key)
                                   (- mu (* (branch)
                                            sigma)))))
                      #'<
                      :key #'car))))
    
    (defres (branching y-cut upper-bounds)
      (branch (res (branching y-cut-nsigmas))
              (let ((fit-params (res (y-cut fit-params))))
    
                (sort (loop
                         for key being the hash-keys in fit-params
                         for fp being the hash-values in fit-params
                         collecting
                           (let ((mu (second fp))
                                 (sigma (third fp)))
                             (cons (first key)
                                   (+ mu (* (branch)
                                            sigma)))))
                      #'<
                      :key #'car))))

The `branch` operator serves multiple purposes.  Branching calculations work by choosing multiple values from a branch list and executing the same expression for different values of the branch list, collecting the results in a hash-table mapping from the branch value to the result.  This is done in such a way that future transformations in the pipeline don't have to know anything about the branching, meaning that even table definitions can be branched.  When defining a branching calculation, the entire result body must be a call to the `branch` operator, which takes the branch list, branching expression, and an optional test argument for the hash-table used for collecting results.  The test should be able to distinguish the values used for branching.

When branching, referring to a target which is also branching according to the same branch list is referencing the result value for that branch, making it easy to express parallel computations.  The branch-list argument must be a simultaneously-branching target, so either the first target to start branching or another branching target connected in a chain of branching targets to the original.  To access the branch value being used, the form `(branch)` can be used.  Alternatively, when nested branching is used one can supply an argument to `branch` specifying a simultaneously-branching target to access the correct branch value.

To smoothen the cut and allow for an entry-level expression, we can create a linear fit to the cut points for each branch value:

    ;; lower fit
    (defres (branching y-cut lower-bounds fit-results)
      (branch (res (branching y-cut-nsigmas))
              (rest
               (multiple-value-list
                (fit (res (branching y-cut lower-bounds))
                     #'polynomial
                     (list 1d0 1d0))))))
    (defres (branching y-cut lower-bounds fit-params)
      (branch (res (branching y-cut-nsigmas))
              (first (res (branching y-cut lower-bounds fit-results)))))
    (defres (branching y-cut lower-bounds fit)
      (branch (res (branching y-cut-nsigmas))
              (let ((ps (res (branching y-cut lower-bounds fit-params))))
                (lambda (x)
                  (polynomial ps x)))))
    (logres-ignore (branching y-cut lower-bounds fit))
    
    ;; upper fit
    (defres (branching y-cut upper-bounds fit-results)
      (branch (res (branching y-cut-nsigmas))
              (rest
               (multiple-value-list
                (fit (res (branching y-cut upper-bounds))
                     #'polynomial
                     (list 1d0 1d0))))))
    (defres (branching y-cut upper-bounds fit-params)
      (branch (res (branching y-cut-nsigmas))
              (first (res (branching y-cut upper-bounds fit-results)))))
    (defres (branching y-cut upper-bounds fit)
      (branch (res (branching y-cut-nsigmas))
              (let ((ps (res (branching y-cut upper-bounds fit-params))))
                (lambda (x)
                  (polynomial ps x)))))
    (logres-ignore (branching y-cut upper-bounds fit))

We can now make a plot of the cut area along with each chosen cut bounds and their linear fits:

    (defres (plot (y-cut branching))
      (let* ((lower-bounds (res (branching y-cut lower-bounds)))
             (upper-bounds (res (branching y-cut upper-bounds)))
             (lower-fit (res (branching y-cut lower-bounds fit)))
             (upper-fit (res (branching y-cut upper-bounds fit)))
             (x-range (res (y-cut x-range)))
             (y-range (res (y-cut y-range)))
             (hist (res (src x-y hist)))
             (hist-alist (map->alist hist))
             (xs (cars (cars hist-alist)))
             (xmin (minimum xs))
             (xmax (maximum xs))
             (ys (cars (cdrs (cars hist-alist))))
             (ymin (minimum ys))
             (ymax (maximum ys)))
        (draw
         (page (list
                (plot2d (append
                         ;; Non-branching
                         (list
                          ;; histogram
                          (line hist)
                          ;; left edge
                          (line (list (cons (car x-range) (car y-range))
                                      (cons (car x-range) (cdr y-range)))
                                :title "Fit Area"
                                :color "black"
                                :style "lines"
                                :line-width 2)
                          ;; right edge
                          (line (list (cons (cdr x-range) (car y-range))
                                      (cons (cdr x-range) (cdr y-range)))
                                :title ""
                                :color "black"
                                :style "lines"
                                :line-width 2)
                          ;; top edge
                          (line (list (cons (car x-range) (cdr y-range))
                                      (cons (cdr x-range) (cdr y-range)))
                                :title ""
                                :color "black"
                                :style "lines"
                                :line-width 2)
                          ;; bottom edge
                          (line (list (cons (car x-range) (car y-range))
                                      (cons (cdr x-range) (car y-range)))
                                :title ""
                                :color "black"
                                :style "lines"
                                :line-width 2)
                          ;; Function legend entry
                          (line (list (cons -100 -100))
                                :title "Upper Cut Functions"
                                :color "red"
                                :style "lines"
                                :line-width 2)
                          (line (list (cons -100 -100))
                                :title "Lower Cut Functions"
                                :color "green"
                                :style "lines"
                                :line-width 2))
                         ;; Branching
                         (loop
                            for key being the hash-keys in lower-bounds
                            for lb being the hash-values in lower-bounds
                            for i from 1
                            appending
                              (let* ((ub (gethash key upper-bounds))
                                     (lowfit (gethash key lower-fit))
                                     (upfit (gethash key upper-fit)))
                                (list
                                 ;; Upper bounds
                                 (line ub
                                       :title (format nil
                                                      "Cut Bounds (nsigma=~,2f)"
                                                      key)
                                       :style "points"
                                       :point-type i
                                       :color "orange"
                                       :point-size 1)
                                 ;; Lower bounds
                                 (line lb
                                       :title ""
                                       :style "points"
                                       :point-type i
                                       :color "orange"
                                       :point-size 1)
                                 ;; Upper fit
                                 (line upfit
                                       :sampling (list :nsamples 1000
                                                       :low (car x-range)
                                                       :high (cdr x-range))
                                       :title ""
                                       :style "lines"
                                       :color "red"
                                       :line-width 2)
                                 ;; Lower fit
                                 (line lowfit
                                       :sampling (list :nsamples 1000
                                                       :low (car x-range)
                                                       :high (cdr x-range))
                                       :title ""
                                       :style "lines"
                                       :color "green"
                                       :line-width 2)))))
                        :legend (legend :location (cons :left :top))
                        :x-title "X"
                        :x-range (cons xmin xmax)
                        :y-title "Y"
                        :y-range (cons ymin (* 2 ymax))))
               :output (work-path "plots/y-cut/branching-cuts.jpg")
               :terminal (jpeg-term)))))

which looks like

![Branching Y-cuts](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/branching-cuts.jpg)

At this point we can create cutting functions, filtered tables, and `X` histograms, all still branching on the nsigma cut:

    ;; Cut function:
    (defres (branching y-cut)
      (branch (res (branching y-cut-nsigmas))
              (let ((lower-fit (res (branching y-cut lower-bounds fit)))
                    (upper-fit (res (branching y-cut upper-bounds fit))))
                (lambda (x y)
                  (and (<= (car (res (y-cut x-range)))
                           x
                           (cdr (res (y-cut x-range))))
                       (<= (funcall lower-fit x)
                           y
                           (funcall upper-fit x)))))))
    (logres-ignore (branching y-cut))
    
    ;; y-cut table
    (defres (branching src y-cut)
      (branch (res (branching y-cut-nsigmas))
              (ltab (res src)
                  ()
                (when (funcall (res (branching y-cut))
                               (field x)
                               (field y))
                  (push-fields)))))
    
    (defres (branching src y-cut x hist)
      (branch (res (branching y-cut-nsigmas))
              (dotab (res (branching src y-cut))
                  ((hist (make-shist '((:name "X" :low -9d0 :high 9d0 :nbins 100)))))
                  hist
                (hins hist (list (field x))))))

This introduces the `ltab` operator which defines a _logical table_.  Logical tables exist only as a language construct and are ultimately removed by `tabletrans` so that they carry no overhead at runtime, but are very convenient for specifying subsets and occasionally supersets of a dataset.  `ltab` takes as arguments the source table, `let*`-like initialization bindings like `dotab`, and a loop body.  Inside the loop body the operator `(push-fields)` specifies where the logical table should copy its fields from the source table.

We can now plot the various cut histograms to see what effect there is:

    (defres (plot (y-cut x hist branching normalized))
      (let* ((hists (res (branching src y-cut x hist)))
             (x-range (res (y-cut x-range)))
             ;; Peak normalization for shape comparison
             (peaks
              (loop
                 for nsigmas being the hash-keys in hists
                 for h being the hash-values in hists
                 collecting (let* ((alist (map->alist h))
                                   (peak (maximum (cdrs alist))))
                              (cons nsigmas
                                    peak))))
             (fact-alist (mapcar (lambda (cons)
                                   (cons (car cons)
                                         (/ (cdr cons))))
                                 peaks))
             (factors (map->hash-table fact-alist 'equal)))
        (draw
         (page (list
                (plot2d (append
                         (list
                          ;; X fit-range bounds
                          (line (list (cons (car x-range) 0)
                                      (cons (car x-range) 1e9))
                                :title "X fit-range"
                                :style "lines"
                                :color "black")
                          (line (list (cons (cdr x-range) 0)
                                      (cons (cdr x-range) 1e9))
                                :title ""
                                :style "lines"
                                :color "black"))
                         (loop
                            for nsigmas being the hash-keys in hists
                            for hist being the hash-values in hists
                            for point-type from 1
                            for color
                            in (list "blue" "green" "red"
                                     ;; some extras in case we try more values
                                     "orange" "purple" "yellow" "brown")
                            collecting
                              (line (* (gethash nsigmas factors)
                                       hist)
                                    :color color
                                    :point-type point-type
                                    :point-size 2
                                    :title (format nil "X Distribution (nsigma=~a)"
                                                   nsigmas)
                                    :style "points")))
                        :title "Comparison of Y-cut effects on X distribution"
                        :legend (legend :front-p t
                                        :location (cons :right :top)
                                        :box t
                                        :width-inc 0.5)
                        :x-title "X"
                        :x-range (cons "*" "*")
                        :y-title "Peak-Normalized Count"
                        :y-range (cons 0 1.3)))
               :output (work-path "plots/X-hist-y-cut-branching.jpg")
               :terminal (jpeg-term)))))

which yields

![Branching Cleaned X Distribution](https://github.com/ghollisjr/cl-ana/blob/master/wiki/dop-large-example/plots/X-hist-y-cut-branching.jpg)

As shown in the plot, the shape of the `X` distribution is not strongly affected by the difference between 1, 2 and 3 sigmas around the Gaussian peak, which means that in principle we could investigate even wider cuts and attempt to optimize our cuts further to minimize the affects of lost-signal-corrections alluded to above.  For the sake of this example however, we can limit ourselves to choosing the 3-sigma cut and select this as our final `Y`-cut:

(needs work)