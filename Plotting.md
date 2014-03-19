Plots are generating using gnuplot.  The structure of the `plotting` sublibrary tries to mirror that of gnuplot itself, minus a few things that were deemed redundant.

# Quick example

As a primer, here's how you would draw a sine function:

    (draw #'sin)

Or as a string formula:

    (draw "sin(x)")

Or maybe alongside its sister:

    (draw (lines #'sin #'cos))

Maybe with some titles:

    (draw (lines (list #'sin :title "sine")
                 (list #'cos :title "cosine")))

Or on separate plots inside a single page:

    (draw (list (plot2d (list (line #'sin :title "sine")))
                (plot2d (list (line #'cos :title "cosine")))))

Finally we can save this to file:

    (draw (list (plot2d (list (line #'sin :title "sine")))
                (plot2d (list (line #'cos :title "cosine"))))
          :terminal (png-term)
          :output "sinusoids.png")

# Plotting structure

Various types are used to (mostly) mirror gnuplot's own structure.  These are then passed to functions for drawing or building compound plotting objects.

The structure is as follows:

* Pages are made of plots
* Plots are made of lines
* Lines are the basic elements you draw, e.g. a collection of data points, a smooth curve, etc.

A page is generated from the `page` function, which takes a list of plots and keyword arguments corresponding to the initargs for a page object.

A plot2d (2-d only plots) is generated from the `plot2d` function, which takes a list of lines and keyword arguments corresponding to the initargs for a plot2d object.

A line is generated from the `line` generic function which takes an object and generates an appropriate line object from this in addition to keyword arguments which are different for each type of object given (which corresponds to the type of line created).  Additionally it is possible to quickly create a list of line objects using the `lines` function which applies `line` to each object, optionally taking a list of the object followed by keyword options for each object (explained further below).

There is a single function for creating plots: `draw`.  `draw` takes as its first argument an object to draw, but has different keyword options as the remaining arguments which depend on what type of object you have given it.  The specific variants are:

* **first argument --> lambda list**
* page --> no remaining arguments
* plot2d --> page initargs
* list of plot2d's --> same as plot2d
* line --> page-args plot-args, where page-args and plot-args are plists containing settings for the page and plot
* list of lines --> same as line
* any other object type --> page-args, plot-args, and line-args which are all plists containing settings for the page, plot, and line object constructed from the object.

(below is due for updating, I'll fix it today)

There is also a question as to how to manage gnuplot sessions, and it is caused by gnuplot's lack of multiple active pages.  If you want each page you draw to be interactive, then you must have a separate gnuplot session for each page.  This can be expensive if you have a few dozen pages you want to look at.  So as a compromise I've included a global variable `*gnuplot-single-session*`.  Set this variable to `t` if you want a single gnuplot session to draw all your pages (the cheaper way); the default is set to `nil` so that each page is interactive.  If you want to free the space/unclutter old pages, `restart-gnuplot-sessions` kills all spawned gnuplot sessions and starts a fresh one.

# `quick-draw` and `quick-multidraw`

Let's start with a very simple plot:

    (quick-draw "sin(x)")

This plots a simple sinusoid.  You can use formulae in the form of strings as a function of "x" to pass to `quick-draw` and `quick-multidraw`.

You can also pass a LISP function:

    (quick-draw (lambda (x) (sin x)))

Plotting LISP functions requires sampling, so there are the `:lower-bounds`, `:upper-bounds`, and `:samples` options for plotting functions if the defaults aren't suitable (these options are passed to `make-line` so they are available there as well).

Data samples as alists are plotted as scatter plots:

    (quick-draw '((1 . 3)
                  (2 . 2)
                  (3 . 1)))

The edge points are a little hard to see, so we can change the axis ranges:

    (quick-draw '((1 . 3)
                  (2 . 2)
                  (3 . 1))
                :x-range '(0 . 4)
                :y-range '(0 . 4))

The `:x-range` and `:y-range` options take cons pairs with the format `(cons low high)`.

You can also plot histograms:

    (defparameter *hist*
      (make-contiguous-hist '((:name "x" :low -3d0 :high 3d0 :nbins 100))))
    (loop
      for i below 10000
      do (hist-insert *hist* (list (alexandria:gaussian-random -3d0 3d0))))
    (quick-draw *hist*)

1-D histograms are plotted with boxes; if you want to plot a histogram using points, just call `map->alist` on the histogram inside the call to `quick-draw`:

    (quick-draw (map->alist *hist*))

2-D histograms are plotted with a color map on the z-axis like we saw before during the histogram section; there is currently no way to visualize error bars on 2-D histogram plots.  Another feature I really want but don't see a way to implement is the ability to re-scale/zoom on the z-axis for 2-D histogram plots.  It may be possible if it were done with the 3-D plotting utilities, but I'm not sure.

Sometimes we want to give labels to axes, titles to plots, etc.  We can do this with the `:x-title`, `:y-title`, `:plot-title`, and `:page-title` options.  `:x-title` and `:y-title` do what they sound like: name the x and y axes.  The distinction between `:plot-title` and `:page-title` is that the page title is not always visible in the visual of the plotted objects; sometimes it's part of the window frame border.  So `:plot-title` is used for the internal title for the entire plot.

`quick-multidraw` is like `quick-draw`, but you can place multiple lines on the same plot.

Example:

    (quick-multidraw '(("cos(x)")
                       ("sin(x)"))

The first argument to `quick-multidraw` is a list of object-specs.  Each object-spec is just a list of arguments to pass directly to `make-line`, so whatever arguments are available to your specific object are available to `quick-multidraw`.  This makes `quick-multidraw` slightly more general than `quick-draw`, so you may find yourself using `quick-multidraw` even for single line plots.

# Explicit page/plot/line handling

This would get tedious quickly if more than a couple of examples were used, so we'll keep it simple:

    (defparameter *page*
      (make-instance
       'page
       :title "Just a couple plots"
       :layout (cons 1 2)
       :dimensions (cons 1300 600)
       :scale (cons 1 1)
       :plots
       (list (make-instance
              'plot2d
              :title "Plot 1"
              :x-range (cons -1 1)
              :y-range (cons -2 2)
              :lines
              (list (make-instance
                     'analytic-line
                     :title "Sine function"
                     :fn-string "sin(x)"
                     :color "blue")
                    (make-instance
                     'analytic-line
                     :title "Cosine function"
                     :fn-string "cos(x)")))
             (make-instance
              'plot2d
              :title "Plot 2"
              :lines
              (list (make-instance
                     'data-line
                     :title "Some data"
                     :style "points"
                     :data (list (cons 1 1)
                                 (cons 2 2)
                                 (cons 3 3)
                                 (cons 4 4))))))))
    (draw *page*)

The `draw` function is the function responsible for sending a page to its gnuplot session.  As you can see the structure of the plot is actually somewhat visible due to the markup language-look of indented LISP code.  This is only necessary for more involved plots however.

The options should be fairly self explanatory; they are all well documented in the source code but as general rules:

* `:style` refers to the type of line/color used to draw the line
* `:title` names the object appropriately for legends, titles, etc.
* `:color` directly selects the color of the line, and uses whatever values gnuplot understands
* `:layout` refers to the heightxwidth of the page in terms of plots and is a cons pair
* `:scale` refers to the amount of scaling to apply to the plots that make up the page

[Next: Generic Math](http://github.com/ghollisjr/cl-ana/wiki/Generic-Math)