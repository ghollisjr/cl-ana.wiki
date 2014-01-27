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

However, if you want to make a second pass over the table, it won't work; in fact, in this case we'll get a division by zero error since `x-count` and `y-count` are both zero.  To remedy this, there's a way to open any table so that each time it's read in completion it can be re-read again: `wrap-for-reuse`.

To use `wrap-for-reuse` in our example, we should have done

    (defparameter *table*
      (wrap-for-reuse
       (open-plist-table '((:x 1 :y 1)
                           (:x 2 :y 4)
                           (:x 3 :y 9)))))

This allows for arbitrarily many passes over the table at the expense of making direct access to properties specific to the type of table a little more difficult.  To return the internal table, we call:

    (internal-table *table*)

and then we can pass this value to whatever type-specific functions we need.