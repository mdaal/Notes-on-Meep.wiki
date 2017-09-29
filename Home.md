Welcome to the Notes-on-Meep wiki!

Here are some notes on installation (For macOS Sierra)

In my experience of installing meep-1.3 on macOS Sierra, I have followed the instructions from multiple different sources. Mainly:

DarkAlexWang's blog ([DarkAlexWang](http://darkalexwang.github.io/)), 

[Meep-discuss] Installation instructions for MacOS Sierra (https://www.mail-archive.com/meep-discuss@ab-initio.mit.edu/msg05719.html),

stevengj's meep repository issues section (mainly issue #64, https://github.com/stevengj/meep/issues/64)

With these three main sources and some help, I, a novice in coding and computer related topics, was able to install meep-1.3 (with abundant time albeit). Hopefully this guide will help others to streamline the process and make things a little easier. 

I began by using DarkAlexWang's blog, since it has the code beautifully set up and ready to be copy and pasted (if you so choose). Start by opening up terminal and installing Xcode using:

    xcode-select --install 

Once it is installed, Homebrew will need to be installed using:

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew doctor
    brew update

Packages will need to be installed to build meep. DO NOT INSTALL GUILE FROM  BREW. This is the only thing that needs to be done differently (more on it after), but the others are fine.

    brew install --with-mpi homebrew/science/hdf5
    brew install homebrew/science/openblas fftw h5utils
    brew install pkg-config
    brew install swig
    brew install automake
    brew install autoconf

Other packages to install (or make sure are installed) as listed by [Meep-discuss] cited above are:

    brew install libunistring
    brew install pkg-config
    brew install libffi
    brew install bdw-gc
    brew install readline

Once these are installed, we can move onto the Guile installation. The reason Guile should not be installed from Homebrew is because some programs that meep uses are only compatible with Guile version 2.0.11 and lower (Homebrew installs the current guile version, which is 2.2.2 or higher). This is mentioned in the [Meep-discuss] cited above, and fully explored in Issue 64 by John Weiner (also in John Weiner's installation experience at https://www.mail-archive.com/meep-discuss@ab-initio.mit.edu/msg05811.html ). 

Essentially, you will want to download the tarball for guile-2.0.11 from https://ftp.gnu.org/gnu/guile/ (mac specific tarball: guile-2.0.11.tar.gz). Expand it and place the file in a folder where you can find it (perhaps create a new folder to put all relevant files in, including meep itself). Now in terminal, you will want to cd into the guile depository and, as provided by John Weiner, execute:

    ./configure LIBFFI_CFLAGS="-I/usr/local/opt/libffi/include -I/usr/local/Cellar/libffi/3.2.1/lib/libffi-
    3.2.1/include" LIBFFI_LIBS="-L/usr/local/opt/libffi/lib -lffi" LDFLAGS="-L/usr/local/opt/gettext/lib -
    L/usr/local/lib -L/usr/local/opt/readline/lib -L/usr/local/Cellar/gettext/0.19.8.1/lib" CPPFLAGS="-
    I/usr/local/opt/gettext/include -I/usr/local/include -I/usr/local/opt/readline/include -
    I/usr/local/Cellar/gettext/0.19.8.1/include"

This will configure the guile script with appropriate CFLAGS and LDFLAGS (worked for me at least), and it should run to completion. Once it is configured, and the Makefile made, you will want to change the file named stime.c. The file that comes with guile 2.0.11 will not work, and to fix this, you will have to download a later version of guile (preferably the latest one), and then replace the stime.c from 2.0.11 with that of the later version. This, along with the above configure script, should allow guile 2.0.11 to 'make' and 'sudo make install' properly.

Once Guile 2.0.11 is functional, you will want to download, configure, make, and install the following programs:

* libpng 1.4.20 (I've tried with different version, but as specified in the [Meep discuss] mentioned above, 1.4.20 was the only libpng tarball that meep installed on. Libpng 1.4.20 can be found at: https://sourceforge.net/projects/libpng/files/libpng14/older-releases/1.4.20beta/).

* h5utils (Download latest tarball (.gz file) from https://github.com/stevengj/h5utils/blob/master/README.md [make sure it is the latest version])

* harminv (Download is made convenient in the meep installation instructions on DarkAlexWang's blog [make sure it is the latest version]) 

* libctl (Download is made convenient in the meep installation instructions on DarkAlexWang's blog [make sure it is the latest version])

* mpb (Download tarball from https://mpb.readthedocs.io/en/latest/Download/ [make sure it is the latest version])

Once all tarballs are downloaded, unpacked, and kept together in a your specific folder, you will use terminal and first set your CPPFLAGS and LDFLAGS to:






(More to come)



 



