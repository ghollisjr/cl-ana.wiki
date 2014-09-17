Plots are generating using [gnuplot](http://www.gnuplot.info/).  The structure of the `plotting` sublibrary tries to mirror that of gnuplot itself, minus a few things that were deemed redundant.  Names of properties, etc. are almost always taken directly from gnuplot.

# Quick example

As a primer, here's how you would draw a sine function:

    (draw #'sin)

Lisp functions are sampled; we can change the sampling and plotting range:

    (draw #'sin
          :line-args (list :sampling (list :low 0
                                           :high (* 2 pi)
                                           :nsamples 500))
          :plot-args (list :x-range (cons 0 (* 2 pi))
                           :y-range (cons -1 1)))

Any function which takes a floating point argument and returns a real value can be plotted (including anonymous functions, very handy).  Or we can plot this as a string formula:

    (draw "sin(x)")

Or alongside its sister:

    (draw (plot2d (lines #'sin #'cos)))

The `lines` function is used for conveniently generating a list of line objects.  Maybe we add some titles:

    (draw (plot2d (lines (list #'sin :title "sine")
                         (list #'cos :title "cosine"))))

Or on separate plots inside a single page:

    (draw
     (page
      (list (plot2d (list (line #'sin :title "sine")))
            (plot2d (list (line #'cos :title "cosine"))))))

Finally we can save this to file:

    (draw
     (page
      (list (plot2d (list (line #'sin :title "sine")))
            (plot2d (list (line #'cos :title "cosine"))))
      :terminal (png-term)
      :output "sinusoids.png"))

As you can see, there are methods for `draw` defined for a page, plot or line, so one only has to wrap what one's plotting as necessary to yield a single page, plot or line object; if a method on `line` is defined for your object, you can use it directly, as is the case for Lisp functions, formulaic strings, alists, and histograms.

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

* **first argument --> remaining arguments**
* page --> no remaining arguments
* plot2d --> page-args being a plist of arguments for the page containing the plot
* line --> page-args plot-args, where page-args and plot-args are plists containing settings for the page and plot
* any other object type --> page-args, plot-args, and line-args which are all plists containing settings for the page, plot, and line object constructed from the object.

### Gnuplot session management

There is also a question as to how to manage gnuplot sessions, and it is caused by gnuplot's lack of multiple active pages.  If you want each page you draw to be interactive, then you must have a separate gnuplot session for each page.  This can be expensive if you have a few dozen pages you want to look at.  So as a compromise I've included a global variable `*gnuplot-single-session*`.  Set this variable to `nil` if you want each page to have its own gnuplot session (the expensive way); the default is set to `t` (the cheaper way).  If you want to free the space/unclutter old pages, `restart-gnuplot-sessions` kills all spawned gnuplot sessions and starts a fresh one.  This is necessary when using the expensive method since there is no nice way to kill the gnuplot session once you're done with a page.

# More `draw` examples

Data samples as alists are plotted as scatter plots:

    (draw '((1 . 3)
            (2 . 2)
            (3 . 1)))

The edge points are a little hard to see, so we can change the axis ranges:

    (draw '((1 . 3)
            (2 . 2)
            (3 . 1))
            :plot-args '(:x-range (0 . 4)
                         :y-range (0 . 4)))

The `:x-range` and `:y-range` options take cons pairs with the format `(cons low high)`.

`draw`ing objects or lines allows the `:page-args` and `:plot-args` for option plists; for objects their is also the `:line-args` argument.

You can also plot histograms:

    (defparameter *hist*
      (make-contiguous-hist '((:name "x" :low -3d0 :high 3d0 :nbins 100))))
    (loop
      for i below 10000
      do (hist-insert *hist* (list (alexandria:gaussian-random -3d0 3d0))))
    (draw *hist*)

1-D histograms are plotted with boxes; if you want to plot a histogram using points, just call `map->alist` on the histogram inside the call to `draw`:

    (draw (map->alist *hist*))

2-D histograms are plotted with a color map on the z-axis like we saw before during the histogram section; there is currently no way to visualize error bars on 2-D histogram plots.  Another feature I really want but don't see a way to implement is the ability to interactively re-scale/zoom on the z-axis for 2-D histogram plots.  It may be possible if it were done with the 3-D plotting utilities, but I'm not sure.

Sometimes we want to give labels to axes, titles to plots, etc.  In general, titles are specified by using the `:title` option for the object.  For plots, there are also the `:x-title` and `:y-title` options.  `:x-title` and `:y-title` do what they sound like: name the x and y axes.  For pages there is also the `:shown-title` option which places a visible title for the page; `:title` is used for e.g. the window title of a page but depends on the terminal type being used.

# Legends/Keys

Most of the time, the default legend settings are appropriate, but when you need to change it, you can specify legend settings for a plot via the `:legend` argument and the `legend` function.

The arguments to `legend` are mostly taken directly from the [gnuplot manual pages](http://gnuplot.sourceforge.net/docs_4.2/node192.html); here are a couple of examples:

## No legend:

    (draw
      (plot2d (list
                (line #'sin
                      :title "Sine")
                (line #'cos
                      :title "Cosine"))
              :legend
              (legend :show nil)))

## Legend with border box:

    (draw
      (plot2d (list
                (line #'sin
                      :title "Sine")
                (line #'cos
                      :title "Cosine"))
              :legend
              (legend :box t)))

## Legend at left-top corner instead of default:

    (draw
      (plot2d (list
                (line #'sin
                      :title "Sine")
                (line #'cos
                      :title "Cosine"))
              :legend
              (legend :location
                      (cons :left :top))))

# Terminal types and rendering images of plots

Choosing which terminal type a page should use is done via the `:terminal` initarg; the default terminal type used is `wxt`.  Setting the output is done via the `:output` initarg; this is used for e.g. the path to the output file for postscript and PNG filess.

## PNG terminal

The `png-term` function is used for generating a string to send as the `:terminal` argument; all options from the gnuplot webpage are supported and should be fairly easy to figure out; the source code is simple as well.

Example:

    (draw (lambda (x) (* x x))
          :line-args (list :title "Parabola" :color "blue")
          :page-args (list :terminal (png-term :size (cons 800 600))
                           :output "parabola.png"))

generates an 800x600 PNG file "parabola.png".

The `ps-term` and `eps-term` functions work similarly, though with different available keyword arguments.

# Extending plot capabilities

The easiest way to allow plotting of arbitrary Lisp objects by simply defining methods on `line` returning a `data-line` object which is a sample of the Lisp object.  This works for 2-D objects; 3-D objects are not yet supported but in principle will be supported by the `plot3d` plot type.

Also: The source code doesn't bite; it's actually a straight forward implementation: gnuplot commands are generated and sent to a running gnuplot instance.  Everything is sent via a pipe; there are no temporary output files etc. so it is easy to extend/modify behavior.

[Next: Generic Math](http://github.com/ghollisjr/cl-ana/wiki/Generic-Math)