First things first, you have to have a working Common Lisp implementation and all the libraries required by the components you wish to use.

# Implementation

If you're on GNU/Linux, chances are SBCL will do fine; I use it for my own data analysis.  (Especially nice is the [Emacs](http://www.gnu.org/software/emacs/) + [SLIME](http://www.common-lisp.net/project/slime/) combo as a front-end to the Lisp REPL.)  If you're on Windows or Mac or want to see more options, try [this.](http://www.cliki.net/common%20lisp%20implementation)

# Dependencies

## Short version: Use quicklisp

(If and when cl-ana is accepted into quicklisp, you'll be able to do this.)

First install the following:

* [quicklisp](http://www.quicklisp.org/beta/)
* [HDF5](http://www.hdfgroup.org/HDF5/)
* [GSL](http://www.gnu.org/software/gsl/)
* [gnuplot](http://www.gnuplot.info/)

Then all you have to do is run this in your favorite LISP implementation:

`(ql:quickload "cl-ana")`

and quicklisp automatically downloads cl-ana and all its LISP dependencies.

## Long version (semi-non-quicklisp)

cl-ana depends on the following libraries on top of whatever implementation of LISP you decide:

* [ASDF](http://www.cliki.net/asdf)
* [HDF5](http://www.hdfgroup.org/HDF5/)
* [GSL](http://www.gnu.org/software/gsl/)
* [CFFI](http://common-lisp.net/project/cffi/)
* [GSLL](http://common-lisp.net/projects/gsll/)
* [Alexandria](http://common-lisp.net/project/alexandria/)
* [iterate](http://common-lisp.net/project/iterate/)
* [antik](http://www.common-lisp.net/project/antik/)
* [cl-csv](https://github.com/AccelerationNet/cl-csv)
* [gnuplot](http://www.gnuplot.info/)
* [external-program] (http://github.com/sellout/external-program)

The LISP library dependencies GSLL, Alexandria, iterate, antik, and cl-csv can all be easily installed via [quicklisp](http://www.quicklisp.org/beta/).  The order of dependency installation should be (along with LISP commands for installing via quicklisp):

1.  HDF5
2.  GSL
3.  gnuplot
4.  external-program `(ql:quickload "external-program")`
5.  CFFI             `(ql:quickload "cffi")`
6.  Alexandria       `(ql:quickload "alexandria")`
7.  GSLL             `(ql:quickload "gsll")`
8.  iterate          `(ql:quickload "iterate")`
9.  antik            `(ql:quickload "antik")`
10. cl-csv           `(ql:quickload "cl-csv")`

# Installing cl-ana

Installation of cl-ana is most easily done by placing the source code in a directory where ASDF will look for it.  If you don't know what I'm talking about, [read this first](http://common-lisp.net/project/asdf/asdf/Configuring-ASDF.html#Configuring-ASDF).  Once you've placed it somewhere ASDF knows about, all you have to do is tell your Lisp implementation to load it:

`(require 'cl-ana)`

This loads all the modules that make up cl-ana.  Also provided is a package for playing around:

`(in-package :cl-ana)`

Each time you want to use cl-ana, all you have to do is fire up the Lisp implementation of your choice and type the above commands into the REPL.

[Next: Tables](https://github.com/ghollisjr/cl-ana/wiki/Tables)