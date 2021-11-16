**Note:** More up-to-date information can be found in [BUILD.md](https://github.com/GrandOrgue/grandorgue/blob/master/BUILD.md), the information below should be considered obsolete.

The GO sources contain a file named .travis.yml. It contains all currently necessary steps for building a GO binary. See https://travis-ci.org/e9925248/grandorgue/ for the results/logs.

-----
The following probably needs updates.

You need OS X >= 10.9.

1) Install a recent Xcode [at least 6.0]

Verify the compiler:

Create hello2.cpp 
~~~
#include <iostream>
#include <mutex>
int main()
{
std::mutex wait;
wait.lock();
std::cout << "Hello Welt\n";
return 0;
}
~~~

Verify the compiler installation with
~~~
c++  -o hello2 hello2.cpp -std=c++11
~~~

2) Install homebrew http://brew.sh/
3) Install depdencies:
~~~
brew update
brew install cmake
brew install gettext
brew install jack
brew install docbook-xsl
brew install fftw
brew install wavpack
brew install libtiff --cc=clang
brew install wxmac --cc=clang
brew link gettext --force
~~~
4) You need to download a GO trunk snapshot from https://sourceforge.net/p/ourorgan/svn/HEAD/tree/trunk/

https://sourceforge.net/p/ourorgan/svn/HEAD/tarball?path=/trunk

Extract the snapshot into a directory.

5) Run in that directory:
~~~
cmake -G "Unix Makefiles" -DCMAKE_CXX_FLAGS=-g -DCMAKE_C_FLAGS=-g -DDOCBOOK_DIR=/usr/local/Cellar/docbook-xsl/1.78.1/docbook-xsl .
make package
~~~

Note: This guide is Work in Progress. If you notice any problems, please help improving it by reporting your problems on our mailing list or in our Discussion forum.
Note 2: There is also a README with building instructions included in the GO trunk snapshot. Instructions given there may be different from those here.