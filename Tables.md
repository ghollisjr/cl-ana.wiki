Tables are an abstraction of datasets analogous to a database: rows of fields (which rightly confuses anyone familiar with farming).

Let's create a simple table to play with:

    (require 'cl-ana)
    (in-package :cl-ana)
    (defparameter *table*
      (open-plist-table '((:x 1 :y 1)
                          (:x 2 :y 4)
                          (:x 3 :y 9))))

At this point you can ask about the column names:

    (table-column-names *table*)

Or ask for the keyword-symbol versions:

    (table-column-symbols *table*)

