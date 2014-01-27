First things first, you have to have a working Common Lisp implementation and all the libraries required by the components you wish to use.

# Implementation

If you're on GNU/Linux, chances are SBCL will do fine; I use it for my own data analysis.  (Especially nice is the [Emacs](http://www.gnu.org/software/emacs/) + [SLIME](http://www.common-lisp.net/project/slime/) combo as a front-end to the Lisp REPL.)  If you're on Windows or Mac or want to see more options, try [this.](http://www.cliki.net/common%20lisp%20implementation)

# Dependencies

cl-ana depends on the following libraries on top of whatever implementation of LISP you decide:

* [ASDF](http://www.cliki.net/asdf)
* [HDF5](http://www.hdfgroup.org/HDF5/)
* [GSL](http://www.gnu.org/software/gsl/)
* [CFFI](http://common-lisp.net/project/cffi/)
* [GSLL](http://common-lisp.net/projects/gsll/)
* [Alexandria](http://common-lisp.net/project/alexandria/)
* [iterate](http://common-lisp.net/project/iterate/)
* [cl-csv](https://github.com/AccelerationNet/cl-csv)
* [gnuplot](http://www.gnuplot.info/)
* [gnuplot_i](http://ndevilla.free.fr/gnuplot/)

The LISP library dependencies GSLL, Alexandria, iterate, and cl-csv can all be easily installed via [quicklisp](http://www.quicklisp.org/beta/).  The order of dependency installation should be (along with LISP commands for installing via quicklisp):

1. HDF5
2. GSL
3. gnuplot
4. gnuplot_i
5. CFFI         `(ql:quickload "cffi")`
6. Alexandria   `(ql:quickload "alexandria")`
7. GSLL         `(ql:quickload "gsll")`
8. iterate      `(ql:quickload "iterate")`
9. cl-csv       `(ql:quickload "cl-csv")`

One note about gnuplot_i: One needs to compile gnuplot_i into a shared library; the standard Makefile does not do this, but [this Makefile from the AUR does](https://aur.archlinux.org/packages/gnuplot_i/).  Just download the tarball, unpack it and replace the Makefile that comes with gnuplot_i with the one in the tarball.

# Installing cl-ana

Installation of cl-ana is most easily done by placing the source code in a directory where ASDF will look for it.  If you don't know what I'm talking about, [read this first](http://common-lisp.net/project/asdf/asdf/Configuring-ASDF.html#Configuring-ASDF).  Once you've placed it somewhere ASDF knows about, all you have to do is tell your Lisp implementation to load it:

`(require 'cl-ana)`

This loads all the modules that make up cl-ana.  Also provided is a package for playing around:

`(in-package :cl-ana)`

Each time you want to use cl-ana, all you have to do is fire up the Lisp implementation of your choice and type the above commands into the REPL.

[Next: Tables](https://github.com/ghollisjr/cl-ana/wiki/Tables)