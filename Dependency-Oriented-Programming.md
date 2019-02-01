Dependency-Oriented Programming (DOP) is the best term I could come up with for a style of programming in which programs are described via recipes for targets and their interdependencies as opposed to explicitly writing an algorithm either procedurally or functionally.  GNU Make is an excellent example of DOP, as are some aspects of spreadsheets.  DOP is well-suited for many programming tasks I've personally run into, from program compilation to data analysis.

cl-ana offers the unique extension to commonly-available DOP tools by allowing the user direct access to a recipe pre-processor which runs the raw target recipes through a pipeline of transformations, with the resulting table of target recipes being "solved" by a standard dependency-solving algorithm.  The user can define and insert arbitrary transformations into this pipeline, relieving the user from the task of resolving dependencies entirely by taking advantage of the common dependency-solving algorithm.

The workflow for using DOP with cl-ana looks like this:

1. Write initial recipes
2. Generate results with `makeres`
3. Edit recipes for debugging or improvement
4. Re-generate results with `makeres-propogate!` and `makeres`

cl-ana's DOP functionality automatically supports result logging, which means that you can exit Lisp and reload results at a later time to pick-up work wherever you left off.  Snapshots of a project can be saved so that, if version control is used for code as well, a kind of version control system for entire analyses is available to the user.

To help understand what all this means in practice, we start with a simple example.  (The initialization code for using DOP will be provided in the full code for this example.)  Say there is a list of data we take as input, called `A`.  We can define this list like this:

    (defres A
      (list 1 2 3 4 5))

The `defres` macro defines a target by its ID along with its recipe.  The ID can be any Lisp form, and will not be evaluated.  The recipe is a body of expressions which is implicitly placed inside a `progn` form, so that the last expression in the body yields the return value.  So, this form defines a target with ID `A` and body `((list 1 2 3 4 5))`.  The body is not evaluated until a call to `makeres` which runs the transformation pipeline along with the dependency-solving algorithm.  We might be interested in a number of properties about `A`, such as its length:

    (defres (length A)
      (length (res A)))

This target would have ID `(length A)` and have a body which would return the length of the list `A` by using the `res` macro.  The `res` macro is the way one refers to other targets, and using `res` to refer to other targets allows the dependency-solving algorithm to know which order to attempt evaluation of targets.

If we typed the above two blocks of code into a properly prepared Lisp instance, we would have a project with two targets waiting for computation.  To actually run the computation, the `makeres` function would need to be used:

    (makeres)

As long as no errors were incurred, the computation would result in having the targets `A` and `(length A)` available for direct access at the REPL or for future computations.  For example,

    (print (res A))
    ==> (1 2 3 4 5)

or

    (print (res (length A)))
    ==> 5

With appropriate settings for the project, there would also be copies of `A` and `(length A)` stored to disk, and depending on the caching method selected, these targets might not actually be taking space in memory until directly requested by a computation or from the REPL.  This allows projects to contain as many targets as allowed by the disk space available, and is not limited by the memory (i.e. the results are stored to disk, but the recipe code still ends up in memory at the moment).

At this point, we may wish to call it a day and continue working later.  With proper settings, all you would have to do is save your project code and close your Lisp session.  Upon restarting Lisp, you could reload your project code and type the following into the REPL:

    (load-project)
    (makeres)

and the above results would be ready to be accessed from disk via `res`.  For the sake of the example, suppose we wanted the square-root of each element of `A`:

    (defres (sqrt A)
      (sqrt A))

and possibly a function which would return the difference between a single argument and the length of `A`:

    (defres fn
      (lambda (x)
        (- x (res (length A)))))

As an aside, functions cannot be saved to disk by cl-ana currently, although if you find a way, you can define your own method (and hopefully tell me how to add it to cl-ana!).  For curiosity, perhaps you'd like to make a plot of this function for later:

    (defres (plot fn)
      (draw
       (page (list
               (plot2d (list
                         (line (res fn)
                               :sampling (list :nsamples 1000
                                               :low 0d0
                                               :high 10d0)
                               :title "fn"
                               :color "red"
                               :style "lines"))))
             :output (work-path "plots/fn.jpg")
             :terminal (jpeg-term))))

This example makes use of the `work-path` function.  `work-path` takes a format string with the same rules as the standard `format` function along with arguments to be parsed into the format string, and returns a path relative to the project work directory, ensuring that all necessary directories exist before returning.  Thus, this example would result in a jpeg image being written to the "plots/fn.jpg" path underneath the project work directory.

To demonstrate the power of DOP, suppose we discover that `A` is missing a few elements, and its correct definition would have been:

    (defres A
      (list 1 2 3 4 5 6 7 8 9 10))

If we entered this new definition into the Lisp instance, then clearly every other target's value would need to change.  Welcome to DOP: All you have to do is enter

    (makeres-propogate!)
    (makeres)

into the REPL to have all dependent results recalculated.  `(makeres-propogate!)` tells cl-ana to propogate the change of `A`'s definition so that dependent targets are set to be computed again, while non-dependent targets will not be recalculated.

Full working code for this example is:

    (require 'cl-ana)
    (in-package :cl-ana)

    (defproject example "/home/user/dop-example/logged-results"
    ;; progresstrans prints progress so you can see how a computation unfolds
      (list #'progresstrans)
      #'open-cache)

    (defres A
      (list 1 2 3 4 5))

    ;; Changed A:
    ;; (defres A
    ;;   (list 1 2 3 4 5 6 7 8 9 10))

    (defres (length A)
      (length (res A)))

    (defres (sqrt A)
      (sqrt A))

    (defres fn
      (lambda (x)
        (- x (res (length A)))))

    (defres (plot fn)
      (draw
       (page (list
               (plot2d (list
                         (line (res fn)
                               :sampling (list :nsamples 1000
                                               :low 0d0
                                               :high 10d0)
                               :title "fn"
                               :color "red"
                               :style "lines"))))
             :output (work-path "plots/fn.jpg")
             :terminal (jpeg-term))))

The following pages dive into the practical details of using DOP with cl-ana in addition to explaining the basics of modifying the transformation pipeline to extend Lisp in ways that are extremely difficult with traditional/established use of macros.

[Next: Using DOP](https://github.com/ghollisjr/cl-ana/wiki/Using-DOP)