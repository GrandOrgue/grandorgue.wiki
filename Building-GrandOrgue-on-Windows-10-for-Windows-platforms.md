	The purpose of this TUTO is to allow Windows users to easily build GrandOrgue using Windows 10 environment.
	Following instructions are based on the Wiki provided by Martin who also creates some of the required repositories and rpm’s.( https://sourceforge.net/p/ourorgan/wiki/Building%20for%20Windows/ )
	Martin has been extremly patient to help setup openSUSE and build GO on Windows for Windows!

	The proposed solution uses a feature from Windows 10 which allows to run a Linux instance within Windows (WSL).
	The TUTO will explain how to install openSUSE and build GrandOrgue installation files.

1 Installing openSUSE using WSL:

	Installation below should work, if you have problems, Windows support page should provide all necessary info : https://docs.microsoft.com/en-us/windows/wsl/install-win10
	Make sure Windows Subsystem for Linux is enable by executing following command in PowerShell:
	Run PowerShell as admin
		- Right clic on the Windows icon in the task bar, select “Search" and type “powershell”
		- Right clic on Windows Powershell and select run as administrator.
	Enable WSL
		- Enter: "Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux"
	Then, to install openSUSE:
	Download and install openSUSE from the Windows store
		- Right clic on the Windows icon in the task bar, select “Search", type “store” and select Microsoft store.
		- Search for "suse" and select openSUSE-Leap-15-1
		- Click on download
		If you get te "connect to Windows Store" window, ignore it and close the window.
		- Clicking on Run will open an openSUSE window and start the iInstallation of openSUSE.
		- Enter username and password when prompted
		- Enter y to accept same password for root
	You now have an openSUSE instance running…
	You should be in the /home/”username”/ directory
	- Enter sudo zypper update
	- Enter your root password and "y" when asked
	- Enter sudo zypper refresh

2 Installing repositories, and missing functions:

	Type the following commands in the openSUSE window. You can just copy and paste line by line below. You will be asked for your root password.
	sudo zypper addrepo http://download.opensuse.org/repositories/windows:/mingw:/win32/openSUSE_Leap_15.1/windows:mingw:win32.repo
	sudo zypper addrepo http://download.opensuse.org/repositories/windows:/mingw:/win64/openSUSE_Leap_15.1/windows:mingw:win64.repo
	sudo zypper addrepo http://download.opensuse.org/repositories/home:/e9925248:/mingw/openSUSE_Leap_15.1/home:e9925248:mingw.repo
	sudo zypper modifyrepo -p 10 home_e9925248_mingw
	sudo zypper refresh
	Enter “a” for trust always when asked
	sudo zypper install rpm-build gcc-c++ cmake gettext-tools docbook-xsl-stylesheets po4a libxslt-tools zip
	Enter “y” to continue when asked

3 Installing GO sources:

    Download the source rpm, by entering following commands in openSUSE window, this will install 32 and 64 bits versions:
    32 bits sources:
    Follow the link with your browser: http://software.opensuse.org/download.html?project=home%3Ae9925248%3Amingw&package=mingw32-grandorgue
    select "Grab binary packages".
    Right clic on the link with src.rpm under open SUSE 15 and select "copy link location"
    Enter " wget " in openSUSE window and right clic to paste the src.rpm address
    Run "rpm -i mingw32-grandorgue????.src.rpm" (replace ??? with rpm file specific name)
    64 bit sources:
    Follow the link : http://software.opensuse.org/download.html?project=home%3Ae9925248%3Amingw&package=mingw64-grandorgue
    select Grab binary packages.
    Right clic on the link for src.rpm under openSUSE 15 and select copy link location
    Enter"wget " in openSUSE window and right clic to paste src.rpm address
    Run "rpm -i mingw64-grandorgue????.src.rpm"
    
4 ASIO:

	if you want to enable ASIO, you need to modify the spec file by entering following commands in openSUSE window (replace ?? with either 32 or 64):
	- vi rpmbuild/SPECS/mingw??-grandorgue.spec
	You are now in the spec file. Move the cursor on the 0 of %define ASIO 0 (this should be first line of the file), type "r" and enter "1". It should now read %define ASIO 1. Enter ”:wq (return)” to save the file
	It is necessary to get the ASIO files from Steinberg ASIO SDK, after agreeing with license (https://www.steinberg.net/en/company/developers.html )
	Because you are not allowed to redistribute the ASIO source files, you can't redistribute the GrandOrgue exe files that you will generate since it would conflict with GO GPL license which requires to distribute sources used for the project.
	Using Windows commands, create a directory at the root of disk C: (e.g. mkdir c:\wsltmp), download the ASIO SDK and extract it in c:\wsltmp\asio. This directory will be easily accessed from the openSUSE instance.
	You should have multiple files and directories but all the  files you need are in “common” and “host” directories.
	Using the openSuse window, copy the .ccp and .h files to rpmbuild/SOURCES:
	- cd rpmbuild/SOURCES
	- cp /mnt/c/wsltmp/asio/common/*.cpp ./
	- cp /mnt/c/wsltmp/asio/common/*.h ./
	- cp /mnt/c/wsltmp/asio/host/asiodrivers* ./
	- cp /mnt/c/wsltmp/asio/host/ginclude.h ./
	- cp /mnt/c/wsltmp/asio/host/pc/asiolist* ./
	If you list the content of the directory with command “ls”, you should have the following files:
	asio.cpp asio.h asiodrivers.cpp asiodrivers.h asiodrvr.cpp asiodrvr.h asiolist.cpp asiolist.h asiosys.h combase.cpp combase.h debugmessage.cpp dllentry.cpp ginclude.h iasiodrv.h register.cpp wxdebug.h

5 Build GO:

	Get back to user directory typing "cd .."  two times in openSUSE window.
	Start build process typing (replace ?? by either 32 or 64):
	- rpmbuild -ba rpmbuild/SPECS/mingw??-grandorgue.spec
	The build should complain about missing packages that need to be installed using command sudo zypper install <missing name="" package="">
	If your list of missing packages is like mine, you can use below instruction to install them:
	For 32 bits:
	- sudo zypper install mingw32-cross-binutils mingw32-cross-gcc mingw32-cross-gcc-c++ mingw32-cross-nsis mingw32-cross-pkg-config mingw32-fftw3 mingw32-fftw3-devel mingw32-filesystem mingw32-jack mingw32-jack-devel mingw32-libgnurx-devel mingw32-libgnurx0 mingw32-wavpack mingw32-wavpack-devel mingw32-wxWidgets-3_0-devel mingw32-wxWidgets-3_0-lang mingw32-zlib-devel mingw32-zlib1
	- Enter “y” to continue install
	For 64 bits:
	- sudo zypper install mingw64-cross-binutils mingw64-cross-gcc mingw64-cross-gcc-c++ mingw64-cross-pkg-config mingw64-fftw3 mingw64-fftw3-devel mingw64-filesystem mingw64-jack mingw64-jack-devel mingw64-libgnurx-devel mingw64-libgnurx0 mingw64-wavpack mingw64-wavpack-devel mingw64-wxWidgets-3_0-devel mingw64-wxWidgets-3_0-lang mingw64-zlib-devel mingw64-zlib1
	- Enter “y” to continue install

	Run build process again (rpmbuild -ba rpmbuild/SPECS/mingw??-grandorgue.spec) which should now proceed and create an exe file (replace ?? by either 32 or 64):</missing>

	Now copy the GO exe files to the wsltmp directory to use them under Windows (replace ???? with GO version and XX with 32 or 64):
	- cp rpmbuild/BUILD/grandorgue????/build-mingw/GrandOrgue????-winXX.exe /mnt/c/wsltmp

Voila, you now have generated latest versions of GrandOrgue for the Windows system.