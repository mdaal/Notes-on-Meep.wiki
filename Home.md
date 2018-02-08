Welcome to the Notes-on-Meep wiki!

Here are some notes on installation (For macOS Sierra)

In my experience of installing meep-1.3 (steps should be the same for meep-1.4.2, the latest version) on macOS Sierra, I have followed the instructions from multiple different sources. Mainly:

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

This will configure the guile script with appropriate CPPFLAGS and LDFLAGS (worked for me at least), and it should run to completion. Once it is configured, and the Makefile made, you will want to change the file named stime.c. The file that comes with guile 2.0.11 will not work, and to fix this, you will have to download a later version of guile (preferably the latest one), and then replace the stime.c from 2.0.11 with that of the later version. This, along with the above configure script, should allow guile 2.0.11 to 'make' and 'sudo make install' properly ('make check' can be used after 'make' to be sure Guile, or any program, has been made properly).

Once Guile 2.0.11 is functional, I changed the CPPFLAGS and LDFLAGS using:

    export CPPFLAGS="-I/usr/local/opt/openblas/include -I/usr/local/opt/fftw/include -I/usr/local/opt/hdf5/include"

    export LDFLAGS="-L/usr/local/opt/openblas/lib -L/usr/local/opt/fftw/lib -L/usr/local/opt/hdf5/lib"

This change in CPPFLAGS and LDFLAGS was provided by the [Meep discuss] mentioned at the top, and ultimately worked for me, despite receiving the following warning while configuring the subsequent programs:

configure: WARNING: cache variable ac_cv_env_CPPFLAGS_value contains a newline
configure: WARNING: cache variable ac_cv_env_LDFLAGS_value contains a newline

Once the CPPFLAGS and LDFLAGS are set, download the following prgrams:

* libpng 1.4.20 (I've tried with different versions, but as specified in the [Meep discuss] mentioned above, 1.4.20 was the only libpng tarball that meep successfully installed on. Libpng 1.4.20 can be found at: https://sourceforge.net/projects/libpng/files/libpng14/older-releases/1.4.20beta/).

* h5utils (Download latest tarball (.gz file) from https://github.com/stevengj/h5utils/blob/master/README.md [make sure it is the latest version])

* harminv (Download is made convenient in the meep installation instructions on DarkAlexWang's blog [make sure it is the latest version]) 

* libctl (Download is made convenient in the meep installation instructions on DarkAlexWang's blog [make sure it is the latest version])

* mpb (Download tarball from https://mpb.readthedocs.io/en/latest/Download/ [make sure it is the latest version])

Once all tarballs are downloaded, unpacked, and kept together in your specific folder, you will enter terminal, cd into one of the programs, and for each:

    ./configure
    make
    make check
    sudo make install

While doing 'make' on each program, there will be errors similar to:

    Makefile:458: *** missing separator.  Stop.

This is due to a problem in the MakeFile of whatever you are trying to 'make', where the custom CPPFLAGS and LDFLAGS will shift down a line, becoming unreadable and obsolete. To fix the problem, open the MakeFile using an editing software (e.g. Sublime), find the specified line, and click back space to where the separated part can be identified with the proper line (there may be two or three instances to correct for every MakeFile). This may seem a little tedious, but it should work.

Once all the previous programs are installed, it is time to install meep itself. There are a couple places to get meep. First is to clone it from GitHub at https://github.com/stevengj/meep, and the second is to download it directly from the ab-initio meep site at http://ab-initio.mit.edu/wiki/index.php?title=Meep_download. I have tried both, and the direct download from the ab-initio website is the one that worked for me. 

*Upon the release of the latest version of meep (1.4.2), downloading from Stevengj's page (https://github.com/stevengj/meep/releases) (unfinished)

Download the tarball, unpack it, place the meep folder somewhere you can find it (preferably with the other programs), and then cd into meep in terminal. To configure meep, I found DarkAlexWang's instructions to be most successful (however, I changed his ./autogen.sh to ./configure):

    ./configure --with-mpi --enable-maintainer-mode --enable-shared --prefix=/usr/local

This should go to completion (with the same configure warnings as previously installed programs), and once it does, you can 'make' meep. This should also go to completion (however, the same MakeFile error process as before will have to be performed). Upon performing 'make check' there will be about 19 tests to check. The test "symmetry" did not pass for me, but it did not matter (for installation at least, it could cause complications while actually using the program). Lastly, you will use 'sudo make install'. Hopefully it should go to completion, and meep is on your computer! 

Again, this was my experience for installing meep, and problems other than those I faced might pop up. In total, it took me about 3 weeks to navigate the internet for instructions and to troubleshoot, but it was well worth it. Hopefully this guide can help someone to streamline the process and make meep installation easier than it currently is.  
   











 



