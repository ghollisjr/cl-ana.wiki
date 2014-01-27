Tables are an abstraction of datasets analogous to a database: rows of fields (which rightly confuses anyone familiar with farming).

Let's create a simple `plist-table` to play with:

    (require 'cl-ana)
    (in-package :cl-ana)
    (defparameter *table*
      (open-plist-table '((:x 1 :y 1)
                          (:x 2 :y 4)
                          (:x 3 :y 9))))
    ==> *TABLE*

At this point you can ask about the column names:

    (table-column-names *table*)
    ==> ("X" "Y")

Or ask for the keyword-symbol versions:

    (table-column-symbols *table*)
    ==> (:X :Y)

To demonstrate the way you typically analyze data in a table, let's compute the mean of `x and `y in the table:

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

