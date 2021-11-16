Windows binary files are automatically built here on GitHub. You can find releases as well as intermediate builds on:

* https://github.com/GrandOrgue/grandorgue/releases
* https://github.com/GrandOrgue/grandorgue/actions

Note: More up-to-date information on building for windows can be found in [BUILD.md](https://github.com/GrandOrgue/grandorgue/blob/master/BUILD.md)

----

If somebody wants to build GO for Windows, my recommendation is to install OpenSuSE Tumbleweed https://software.opensuse.org/distributions/tumbleweed (in a Virtual Machine, eg Virtual Box. I would recommend >= 1 GB RAM and >= 20 G of harddisc space),

Run in a terminal:

~~~~
sudo zypper addrepo http://download.opensuse.org/repositories/windows:mingw:win32/openSUSE_Tumbleweed/windows:mingw:win32.repo
sudo zypper addrepo http://download.opensuse.org/repositories/windows:mingw:win64/openSUSE_Tumbleweed/windows:mingw:win64.repo
sudo zypper addrepo http://download.opensuse.org/repositories/home:e9925248:mingw/openSUSE_Tumbleweed/home:e9925248:mingw.repo
sudo zypper modifyrepo -p 10 home_e9925248_mingw 
sudo zypper refresh
sudo zypper install rpm-build gcc-c++ cmake gettext-tools docbook-xsl-stylesheets po4a libxslt-tools zip
~~~~


Download the src.rpm from:
http://software.opensuse.org/download.html?project=home%3Ae9925248%3Amingw&package=mingw32-grandorgue
http://software.opensuse.org/download.html?project=home%3Ae9925248%3Amingw&package=mingw64-grandorgue

Install it with

~~~~
rpm -i mingw??-grandorgue????.src.rpm
~~~~

If you want to build with asio, change in your home directory in the folder rpmbuild/SPECS in the file mingw??-grandorgue.spec

~~~~
%define with_asio 0
~~~~

to

~~~~
%define with_asio 1
~~~~

Extract the individual ASIO SDK files to rpmbuild/SOURCES.

Run

~~~~
rpmbuild -ba rpmbuild/SPECS/mingw??-grandorgue.spec
~~~~

The first build will complain, that a package is missing. To install them, just run

~~~~
sudo zypper install <package-name>
~~~~

Then rerun rpmbuild.


-----


[Footnotes - building for Windows](https://github.com/GrandOrgue/grandorgue/wiki/Footnotes---building-for-Windows)