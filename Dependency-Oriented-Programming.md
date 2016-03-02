Dependency-Oriented Programming (DOP) is the best term I could come up with for a style of programming in which programs are described via recipes for targets and their interdependencies as opposed to explicitly writing an algorithm either procedurally or functionally.  GNU Make is an excellent example of DOP, as are spreadsheets to a limited fashion.  DOP is well-suited for many programming tasks I've personally run into, from program compilation to data analysis.

cl-ana offers the unique extension to commonly-available DOP-like tools by allowing the user direct access to a recipe pre-processor which runs the raw target recipes through a pipeline of transformations, with the resulting table of target recipes being "solved" by a standard dependency-solving algorithm.  The user can define and insert arbitrary transformations into this pipeline, relieving the user from the task of resolving dependencies entirely by taking advantage of the common dependency-solving algorithm.

To help understand what this means in practice, we start with a simple example.  (The initialization code for using DOP will be provided in the full code for this example.):  Say there is a list of data we take as input, called `A`.  We can define this list like this:

    (defres A
      (list 1 2 3 4 5))

The `defres` macro defines a target by its ID along with its recipe.  The ID can be any Lisp form, and will not be evaluated.  The recipe is a body of expressions which is implicitly placed inside a `progn` form, so that the last expression in the body yields the return value.