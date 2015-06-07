Tables are an abstraction of datasets analogous to a database: rows of fields (which rightly confuses anyone familiar with farming).

# Plist example

Let's create a simple `plist-table` to play with:

    (require 'cl-ana)
    (in-package :cl-ana)
    (defparameter *table*
      (open-plist-table '((:x 1 :y 1)
                          (:x 2 :y 4)
                          (:x 3 :y 9))))

At this point you can ask about the field names:

    (table-field-names *table*)
    ==> ("X" "Y")

Or ask for the keyword-symbol versions:

    (table-field-symbols *table*)
    ==> (:X :Y)

To demonstrate the way you typically analyze data in a table, let's compute the mean of `x` and `y` in the table:

    (let ((x-count 0)
          (x-sum 0)
          (y-count 0)
          (y-sum 0))
      (do-table (row-index *table*)
          ("X"
           "Y")
        (incf x-count)
        (incf x-sum x)
        (incf y-count)
        (incf y-sum y))
      (list (/ x-sum x-count)
            (/ y-sum y-count)))
    ==> (2 14/3)

The `row-index` argument is a symbol which will have the row number bound to it during each iteration of the loop, and `*table*` is the table being looped over.

Notice that we were able to refer directly to `x` and `y` in the table body.  This is a feature of `do-table`.  The second argument to `do-table` is a list of field names to be active during the loop over the table; the symbol versions of these names (case sensitive, e.g. `x` vs. `|x|`) are then available in the loop body taking the appropriate values for each row.  Alternatively, if you wanted something other than `X` to store the value of field "X", say, `var`, you could do this:

    (do-table (row-index *table*)
        ((var "X")
         "Y")
      ...)

There is also the option to not specify the fields at all, passing `()` as the field-selection list:

    (do-table (row-index *table*)
        ()
      ...)

This is possible but runs slightly (around 16% in my testing) longer when doing so.  I may be able to remove this inefficiency at some point, but it appears to be due to compiler optimizations when the fields are specified at compile time (hurrah macros!).  You also will not be able to add a `declare` statement at the top of the loop body when doing this, but all other features are safe to use, e.g. referring to the lispified-symbol versions of the field names.

# Multiple passes over a table

After we ran the first example, if you wanted to make a second pass over the table, it won't work; in fact, in this case we'll get a division by zero error since `x-count` and `y-count` are both zero due to the loop body never getting executed.  To remedy this, there's a way to open any table so that each time it's read in completion it can be re-read again: `wrap-for-reuse`.

To use `wrap-for-reuse` in our example, we should have done

    (defparameter *table*
      (wrap-for-reuse
       (open-plist-table '((:x 1 :y 1)
                           (:x 2 :y 4)
                           (:x 3 :y 9)))))

This allows for arbitrarily many passes over the table at the expense of making direct access to properties specific to the type of table a little more difficult.  To return the internal table, we call:

    (internal-table *table*)

and then we can pass this value to whatever type-specific table functions we need.

# Survey of table types

You've already been exposed to the `plist-table`, which is mostly useful for small datasets easily contained in memory.  The full list of table types supported out-of-the-box are:

* **hdf-table**: Uses HDF5 datasets for storing the table data.  Since HDF5 stores type information in the dataset, this means you can read datasets from files and have the data automatically converted into Lisp data types without having to know about the underlying structure.
* **hdf-table-chain**: A chain of hdf-tables which is supposed to contain datasets of the same type, but split across multiple files.  hdf-table-chains are read-only.
* **ntuple-table**: Uses ntuples as provided by GSL and used by [PAW](http://paw.web.cern.ch/paw/).  ntuples do not (as far as I know) store type information in the data files, so you'll have to keep track of them manually if you decide to/are forced to use them.
* **csv-table**: Allows read-write of datasets using Comma Separated Value files (CSVs).  For data types which print themselves in a form which `read` understands, you don't have to keep track of the field types in order to have values automatically converted into Lisp equivalents.  Otherwise there will most likely be an error upon attempting to read the data; more work on this in the future.  Strings are handled appropriately as long as it does not start with a reader macro.
* **plist-table**: Useful for in-memory datasets and testing, but not ideal for much else.
* **table-chain**: An abstraction for accessing multiple tables containing portions of the same dataset distributed across multiple files.  The tables going into the chain can be of any type of table which has been defined already or by the user.  The disadvantage is that it is not easy to get data about the table which requires knowledge of what specific type the table is.  Of course if you're distributing data in different types of tables then you probably don't care about this anyway, and otherwise you can assume the type of table from the start.

`hdf-table` and `ntuple-table` are both instances of `typed-table`, which is important only in that when you create typed-tables you have to specify what the types of the fields are.  Types are specified using a `typespec`.

# Typespecs

Typespecs are a general way of specifying types of data, useful for converting data to be used in, say, C routines.  They are necessary for using typed-tables such as hdf-tables and ntuple-tables.  There are three basic kinds of typespecs:

1. Basic types understood by CFFI and denoted by symbols, which include `:int`, `:char`, `:float`, etc.
2. Array typespecs to denote multidimensional arrays of data.  The format for an array typespec is a list starting with `:array`: `(:array element-type dim-size1 dim-size2 ...)` where `element-type` is another typespec denoting the element type for the array and each `dim-sizeX` is an integer denoting the size of the array in each dimension.
3. Compound typespecs to denote compound data types, also known as structures.  The format for a compound typespec is a list starting with `:compound`: `(:compound field-name-specs)` where `field-name-specs` is an alist mapping the structure field names (as strings) to the typespec of each field.

## Examples

* Double-float value ==> `:double`
* 1-D Array of 5 short integers ==> `'(:array :short 5)`
* Struct containing two integer fields `x` and `y` ==> `'(:compound (("x" . :int) ("y" . :int)))`

There are a number of utilities available for working with typespecs; check the package file for typespec to see the full list of utilities.

## Strings

Strings are a tough spot when interfacing Lisp and C-like systems.  The best solution currently is to use a character array which is long enough to store whatever strings you're interested in, along with an integer value which states the length of the character array which is significant (so that all strings don't have to have the same length).  Then you can use the function `char-vector->string` to convert the array & significant length into a Lisp string.  You can use whatever method you want to achieve this, e.g. compound types; for another example see the serialization/histogram.lisp file.

# Using typed-tables

## Simple example

Let's create an `hdf-table` with two fields "x" and "y" which are both double-float values.  To do this, we'll have to open an `hdf-file` first:

    (defparameter *hdf-file* (open-hdf-file "test.h5"
                                            :direction :output
                                            :if-exists :supersede
                                            :if-does-not-exist :create))

The options for `open-hdf-file` are analogous for the Lisp function `open` intentionally, and `open-hdf-file` supports all the options and behavior of `open` (as much as I have tested).  Now that we have an open `hdf-file`, we can create an `hdf-table` for writing:

    (defparameter *hdf-table*
      (create-hdf-table *hdf-file* "/test"
                        '(("x" . :double)
                          ("y" . :double))))

The arguments to `create-hdf-table` are an hdf-file, the path inside of the hdf-file to place the table (it's an HDF5 thing, use `hdf-mkgroup` to create new groups/directories inside the file), and an alist mapping field names to their typespecs.

Now that we've created the table, let's write some random gibberish in there:

    (loop
      for i below 10
      do (let ((i (float i 0d0)))
           (table-push-fields *hdf-table*
             (|x| i)
             (|y| (sqrt i)))))

and cleanup after ourselves:

    (table-close *hdf-table*)
    (close-hdf-file *hdf-file*)

After this, we have a file "test.h5" which we can call h5dump on (since you should have installed HDF5 already).  On my system I get nice output showing each integer from 0 to 9 along with its square root.

Instead of explicitly opening and closing the hdf-file, it is often better to use the `with-open-hdf-file` macro like this:

    (with-open-hdf-file (file "test.h5"
                              :direction :output
                              :if-exists :supersede
                              :if-does-not-exist :create)
      <do stuff with file>...)

The body of the `with-open-hdf-file` expression will be executed with `file` being bound to a freshly created hdf-file and closed after the body executes.  One can also use `:direction :input` to allow for cleanly reading data from an hdf-file, though for reasons I'll show this is actually seldom necessary.

Now it's time to read the data from the table back into Lisp.  To do this easily, we'll make use of the `hdf-table-chain` table type:

    (defparameter *hdf-table-chain*
      (wrap-for-reuse
       (open-hdf-table-chain (list "test.h5") "/test")))

We have to specify the list of file names to open in succession and the common path to the dataset in each hdf-file; the dataset path must be the same for each file in the chain.  We can again compute the average of each value as follows:

    (let ((x-count 0)
          (x-sum 0)
          (y-count 0)
          (y-sum 0))
      (do-table (row-index *hdf-table-chain*)
          ("x"
           "y")
        (incf x-count)
        (incf x-sum |x|)
        (incf y-count)
        (incf y-sum |y|))
      (list (/ x-sum x-count)
            (/ y-sum y-count)))
    ==> (4.5 1.930600052603572)

Finally, to cleanup:

    (table-close *hdf-table-chain*)

The other table types are all similar in their usage, and the convention for creating/opening tables is that there are two functions for some table type `table-type`: `create-table-type` and `open-table-type`.  Use the Lisp function `describe` to see the documentation for these various table types to learn more about their usage, etc.

## More complicated example

Now to show how compound and array fields are handled.  We'll start with creating the table and writing data to it.  To make use of `with-open-hdf-file` this will all be one code block:

    (with-open-hdf-file (hdf-file "test.h5"
                                  :direction :output
                                  :if-does-not-exist :create
                                  :if-exists :supersede)
      (let ((hdf-table (create-hdf-table hdf-file "/test"
                                         '(("struct" . (:compound ("x" . :double)
                                                                  ("y" . :double)))
                                           ("array" . (:array :double 5))))))
        (loop
           for i from 1 below 10
           do (let ((i (float i 0d0)))
                (table-push-fields hdf-table
                  (|struct| (list :|x| i
                                  :|y| (expt i 1.5d0)))
                  (|array| (vector i i i i i)))))
        (table-close hdf-table)))

When writing to a field which is itself a compound type, we represent this with a plist.  If you want to use an actual structure for the computation for efficiency reasons, there is the useful function `object->plist` from clos-utils which converts a structure into a plist.

Arrays are represented with tensors (covered more later on).  Tensors solve the problem of multidimensional Lisp arrays not having a recursive structure; this makes them difficult to write algorithms for.  Tensors on the other hand do have recursive structure; e.g. a 2-D array as a tensor is a list of lists, or vector of vectors, or even a list of vectors.

There is slight inconvenience to using arrays in that you cannot use the `#(...)` reader macro to represent vectors; you have to use the `vector` function.  (This seems to be due to the reader macro being interpreted during/before macro expansion; I may be able to fix it in the future, but probably not.)  You are not required to use vectors to represent foreign arrays; any sequences work, though vectors are often the best choice.

Let's compute some things using this table:

    (let ((table (open-hdf-table-chain (list "test.h5")
                                       "/test"))
          (array-sum 0)
          (array-count 0)
          (x-sum 0)
          (x-count 0))
      (do-table (row-index table)
          ("struct"
           "array")
        (incf array-sum |array|)
        (incf array-count)
        (incf x-sum (getf |struct| :|x|))
        (incf x-count))
      (list (/ array-sum
               array-count)
            (/ x-sum
               x-count)))
    ==> (#(5.0 5.0 5.0 5.0 5.0) 5.0)

Notice how we were able to compute the average of a vector without any special treatment; this is one of the benefits the generic math & tensor sublibraries provide.

# Functionally reading from tables

So far we have only used `do-table` to read from tables, but there is another useful way to analyze the contents of a table when one needs to programmatically specify the field names: the function `table-reduce`.  The usage for `table-reduce` is well documented via `describe`, but in short it takes as arguments the table, the field names to activate, and a function which takes as a first argument the state of the computation and the rest of the arguments being the field values in the order they were given to `table-reduce`.  The state value is taken from the last value returned by the function reducing the table, and can be given an initial value via keyword argument `:initial-value`.  This is useful for doing things like accumulating lists from the data, or counting rows meeting certain criteria, etc.

# Optimization

`do-table` can handle a `declare` statement at the top of the loop body, as well as specifying a type for the `row-index` variable.  To specify the row-index type, simply give a list of the row-index variable symbol and the type instead of just the row-index variable symbol.  To specify the types of the fields being accessed from the table, you can refer to them directly in a declare statement at the top of the loop body.

Let's do this for our first compute-the-mean example:

    (let ((x-count 0)
          (x-sum 0)
          (y-count 0)
          (y-sum 0))
      (do-table ((row-index fixnum) *hdf-table-chain*)
          ("x"
           "y")
        (declare (fixnum |x|)
                 (fixnum |y|))
        (incf x-count)
        (incf x-sum |x|)
        (incf y-count)
        (incf y-sum |y|))
      (list (/ x-sum x-count)
            (/ y-sum y-count)))

For large datasets these optimizations can have a significant impact on performance.

# Adding new kinds of tables

To add a new kind of table, all you have to do is define two methods for each way the table can be accessed in addition to the creation/opening functions and the `table-close` generic function which cleans up after the table; e.g. if you only want to read from a table, then you only have to define 2 methods for reading, an open function and a method on `table-close` (4 total)

If you don't have to clean up after your table, then the default method on `table-close` is sufficient.

The model for writing is that each table has a row which can be written to and then committed to the table once all the field values are set appropriately.  The appropriate generic functions are:

* `table-set-field`: Sets the field value in the current row.
* `table-commit-row`: Commits the current row to the table and readies the next row for writing if necessary.

The model for reading data from the table is similar to the model for writing: There is a current row being read from, and each field in this row can be accessed.  The appropriate methods are:

* `table-get-field`: Gets the field value from the current row.
* `table-load-next-row`: Loads the next row for reading.

There is an assumption that prior to calling `table-load-next-row` the current row is undefined, so it is generally bad to call `table-get-field` before `table-load-next-row` has been called.

Once you have defined these methods, you can use `table-reduce`, `do-table`, and `table-push-fields` just as with the table types already provided.

In the case of typed-tables, if you want to extend typed-table your job is slightly easier.  The only methods you have to define are the open/create/close functions and `table-load-next-row` or `table-commit-row`, as the get/set-field functions are automatically defined.  The catch is that you have to store row data as a foreign object; the pointer to this object is a slot in `typed-table`.  This means that you have to correctly allocate/free space.  This is made easier by `typespec-foreign-alloc` which allocates space given a typespec and the number of objects of this typespec you wish to allocate, whereas `foreign-free` as provided by CFFI is sufficient for freeing the space.

# Better way to use tables

The usage of tables with cl-ana above is more or less the same as how you would do it in any other language.  However: [makeres](http://github.com/ghollisjr/makeres/) combined with [makeres-macro](http://github.com/ghollisjr/makeres-macro/) and [makeres-table](http://github.com/ghollisjr/makeres-table) (all built on top of cl-ana) provide a more declarative, dependency oriented way to do data analysis with tabular data.  They allow for results from processing tables to be specified individually, yet are computed via a minimal number of passes over all source datasets.  Combined with [logres](http://github.com/ghollisjr/logres) and [logres-table](http://github.com/ghollisjr/logres-table) they provide a session-style data analysis environment, with result versioning (load and store) and automatic dependency management in response to changes in parameters or definitions of result targets.

[Next: Histograms](http://github.com/ghollisjr/cl-ana/wiki/Histograms)