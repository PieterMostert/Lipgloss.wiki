Besides Python 3, you'll need [PuLP](https://pythonhosted.org/PuLP/main/installing_pulp_at_home.html#installation) and [GLPK](https://www.gnu.org/software/glpk/) installed. If you have trouble installing GLPK, see the README pdf for a work-around. It appears that on Mac OS, [Tkinter](https://wiki.python.org/moin/TkInter) will also need to be installed. 

## Notes:
### Windows

[winglpk](http://winglpk.sourceforge.net/) can be used.

### Mac

From Louis Katz, on installing GLPK on Mac OS 10.11:
> - Install Command Line Development tools (this comes up automatically when you try to install : https://ftp.gnu.org/gnu/glpk/)
> directions https://hichenwang.blogspot.com/.../fw-installing-glpk-on...
> - after the development tools installs you have to apparently rerun ./configure --prefix=/usr/local

For installing Tkinter, the following links may be useful: 

https://www.python.org/download/mac/tcltk/

http://bohumirzamecnik.cz/blog/2014/install-tkinter-with-python-3-on-mac/

### Linux

See [here](https://scaron.info/blog/linear-programming-in-python-with-pulp.html) for how to install on Debian or Ubuntu.