DOP with cl-ana is most useful when working on large projects; my personal use case has been particle physics data analysis, which requires both large datasets and large numbers of intermediate results for quality control and exploration of methods and data selection for obtaining final results.  I've modelled the following problem on my personal experiences so that the advantages and potential disadvantages of DOP as I see them can be best displayed.

# Setting Up DOP

For ease of use, this example will use the `:cl-ana` package:

    (require 'cl-ana)
    (in-package :cl-ana)

All DOP code belongs to a _project_.  Each project is defined by the `defproject` macro:

    (defproject wiki-example "/home/user/dop-large-example/logged-results"
      (list #'macrotrans #'branchtrans #'tabletrans #'progresstrans)
      (fixed-cache 5))

This would define a project called `wiki-example` which would have all results stored under the "/home/user/dop-large-example/logged-results" directory, which would be created if it does not already exist.  The transformation pipeline is a list of functions into which the project's target recipe table is fed into in the order they occur, and the result of each function is fed into the next, yielding the final target table to be computed.  This example uses

1. `macrotrans`: Enables special macros defined by `define-res-macro` which are expanded after compile time unlike ordinary macros.  These "res-macros" are needed to allow further transformations to work properly, especially `tabletrans`.  `macrotrans` must always be placed before `tabletrans` whenever it is used, and should generally be placed at the start of the pipeline unless you can find a good reason to do otherwise.
2. `branchtrans`: Enables branching computations.  Branching computations are implicitly parallel (as seen by other transformations, not by the CPU yet), meaning that different versions of results can be calculated and kept separate from each other without the user needing to explicitly manage them with e.g. a hash-table or otherwise.  At the moment, the different settings to branch on must be known outside of the DOP system, though it may be possible to remove this limitation in the future.  It's generally useful for exploring settings or different methods.
3. `tabletrans`: `tabletrans` is a killer-feature of cl-ana's DOP in my humble opinion, as it provides heavy optimizations for looping over tabular data which allow separate definition of results to be computed in single passes and easy definitions of subsets of data, all while minimizing the number of passes executed over source data (large-data optimization).
4. `progresstrans`: Basic transformation which prints the progress of the computation to standard output so that you can see what's happening.

These are what I consider to be the most useful transformations provided with cl-ana, although others are provided by `cl-ana.makeres`.  (In the [next pages](https://github.com/ghollisjr/cl-ana/wiki/Creating-Your-Own-Language) I describe how to define your own transformations, and describe a few transformations I personally experimented with and used successfully for my own data analysis.)  The caching algorithm is the last required argument, and controls the way in which results are shifted between disk and memory.  Without caching, mid to large sized projects can consume memory from even the best-equipped PCs.  There are two caching options provided with `cl-ana.makeres`: `open-cache` for no caching, and `fixed-cache` for only allowing a fixed number of targets to be kept in memory.  (`singleton-cache` is just a special-case of `fixed-cache` which I left in the code for future reference.)  There is no way currently to control for amount of memory used directly, but as a matter of practicality `fixed-cache` with a reasonable number of targets tends to be good enough.

Next are settings for `tabletrans`:

    (ensure-table-binding-ops)
    (ensure-table-op-expanders)
    (setf *print-progress* 10)

The `ensure-*` functions are necessary to tell `macrotrans` about the operators used by `tabletrans`, and `*print-progress*` tells `tabletrans` to print the progress over each table pass every 10 rows.  As an optional but often useful feature, I often include the following function in my project definition code:

    (defun project-graph->png ()
      (dot->png (dot-compile "/home/user/dop-large-example/6bar-graph.dot"
                             :if-exists :supersede)
                "/home/user/dop-large-example/6bar-graph.png"))

This function generates a PNG image of your project's dependency graph at "/home/user/dop-large-example/6bar-graph.png" and a corresponding ASCII .dot description file, provided you have [graphviz](http://www.graphviz.org/) installed.  Though not technically necessary, having the ability to visualize your entire project can be useful, not only for your own understanding but also for finding bugs.

# Source data

(This section needs work)