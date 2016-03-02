Dependency-Oriented Programming (DOP) is the best term I could come up with for a style of programming in which programs are described via recipes for targets and their interdependencies as opposed to explicitly writing an algorithm either procedurally or functionally.  GNU Make is an excellent example of DOP, as are spreadsheets to a limited fashion.  DOP is well-suited for many programming tasks I've personally run into, from program compilation to data analysis.

cl-ana offers the unique extension to commonly-available DOP-like tools by allowing the user direct access to a recipe pre-processor which runs the raw target recipes through a pipeline of transformations, with the resulting table of target recipes being "solved" by a standard dependency-solving algorithm.  The user can define and insert arbitrary transformations into this pipeline, relieving the user from the task of resolving dependencies entirely by taking advantage of the common dependency-solving algorithm.

The workflow for using DOP with cl-ana looks like this:

1. Write initial recipes
2. Generate results with `makeres`
3. Edit recipes for debugging or improvement
4. Re-generate results with `makeres`

cl-ana's DOP functionality automatically supports result logging, which means that one can exit Lisp and reload results at a later time to pick-up work wherever you left off.  Snapshots of a target can be saved so that, if version control is used for code as well, a kind of version control system for entire projects is available to the user.

To help understand what all this means in practice, we start with a simple example.  (The initialization code for using DOP will be provided in the full code for this example.)  Say there is a list of data we take as input, called `A`.  We can define this list like this:

    (defres A
      (list 1 2 3 4 5))

The `defres` macro defines a target by its ID along with its recipe.  The ID can be any Lisp form, and will not be evaluated.  The recipe is a body of expressions which is implicitly placed inside a `progn` form, so that the last expression in the body yields the return value.  So, this form defines a target with ID `A` and body `((list 1 2 3 4 5))`.  The body is not evaluated until a call to `makeres` which runs the transformation pipeline along with the dependency-solving algorithm.  We might be interested in a number of properties about `A`, such as its length:

    (defres (length A)
      (length (res A))

This target would have ID `(length A)` and have a body which would return the length of the list `A` by using the `res` macro.  The `res` macro is the way one refers to other targets, and using `res` to refer to other targets allows the dependency-solving algorithm to know which order to attempt evaluation of targets.

If we typed the above two blocks of code into a properly prepared Lisp instance, we would have a project with two targets waiting for computation.  To actually run the computation, the `makeres` function would need to be used:

    (makeres)

As long as no errors were incurred, the computation would result in having the targets `A` and `(length A)` available for direct access at the REPL or for future computations.  For example,

    (print (res A))
    ==>
    (1 2 3 4 5)

or

    (print (res (length A)))
    ==>
    5

With appropriate settings for the project, there would also be copies of `A` and `(length A)` stored to disk, and depending on the caching method selected, these targets might not actually be taking space in memory until directly requested by a computation or from the REPL.