Tables are an abstraction of datasets analogous to a database: rows of fields (which rightly confuses anyone familiar with farming).

Let's create a simple `plist-table` to play with:

    (require 'cl-ana)
    (in-package :cl-ana)
    (defparameter *table*
      (open-plist-table '((:x 1 :y 1)
                          (:x 2 :y 4)
                          (:x 3 :y 9))))

At this point you can ask about the column names:

    (table-column-names *table*)
    ==> ("X" "Y")

Or ask for the keyword-symbol versions:

    (table-column-symbols *table*)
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

Notice that we were able to refer directly to x and y in the table body.  This is a feature of `do-table`.  The second argument to `do-table` is a list of field names to be active during the loop over the table.  Alternatively, if you wanted something other than `x` to store the value of field "X", you could do this:

    (do-table (row-index *table*)
        ((x "X")
         "Y")
      ...)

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

* **hdf-table**: Uses HDF5 datasets for storing the table data.  Since HDF5 stores type information in the dataset, this means you can read datasets from files and have the data automatically converted into LISP data types without having to know about the underlying structure.
* **ntuple-table**: Uses ntuples as provided by GSL and (I believe) used by [PAW](http://paw.web.cern.ch/paw/).  ntuples do not store type information in the data files, so you'll have to keep track of them manually if you decide to/are forced to use them.
* **csv-table**: Allows read-write of datasets using Comma Separated Value files (CSVs).  For data types which print themselves in a form which `read` understands, you don't have to keep track of the field types in order to have values automatically converted into LISP equivalents.  Otherwise there will most likely be an error upon attempting to read the data; more work on this in the future.
* **plist-table**: Useful for in-memory datasets and testing, but not ideal for much else.