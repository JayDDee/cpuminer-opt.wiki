Compiling cpuminer-opt from source code requires a different environment depending on the operating system used. Once the environment has been created the actual compile procedure is the same for all supported architectures and operating systems. 

A package is available for Windows on x86_64 with precompiled binaries which can be used instead of compiling from source for those who feel uncomfortable with compiling. There are no such binaries available for ARM64 or MacOS.

# Linux build environment

The following is based on Ubuntu and also applies to other Debian based Linux distributions. Fedora and other distributions have different package managers and may have slightly different package naming. Some packages may have separate runtime and development versions of the same package. Ensure the development or source code versions are installed.

Make sure you have the basic development packages installed. Here is a good start:

http://askubuntu.com/questions/457526/how-to-install-cpuminer-in-ubuntu

Install any additional dependencies needed by cpuminer-opt. The list below
are some of the ones that may not be in the default install and need to
be installed manually. There may be others, read the compiler error messages,
they will give a clue as to the missing package.

The following command should install everything you need on Debian based distributions. 

`$ sudo apt-get install build-essential automake libcurl4-openssl-dev libjansson-dev libgmp-dev zlib1g-dev git`

cpuminer-opt can now be compiled on Linux, see compiling section below.

# Windows build environment

cpuminer-top is compiled on Windows using MSys2 and MinGW64. This installs a Linux-like environment where cpuminer-opt can be compiled and run on a Windows computer. MS Visual Studio is not supported.
CPUs based on the x86_64 architecture (Intel & AMD) require Windows-7 64bit and newer. ARM64 CPUs require Windows-11 or newer.

Windows on ARM64 is new and evolving quickly, stay up to date for fewer issues. Update Windows & MSys2 frequently.

#### Install MSys2 MinGW64

Download and install the latest version of msys2-x86_64 from https://www.msys2.org/. The x86_64 installer will install MSys2 on ARM64 CPUs as well as x86_64.

Update packages and install the mingw toolchain but leave the MSYS2 MSYS window open at the end to install more packages in the next step.

Install the following additional packages required for compiling cpuminer-opt

`$ pacman -S autotools libcurl-devel mingw-w64-x86_64-curl gmp-devel jansson-devel openssl-devel zlib-devel`

Other desired packages can also be installed at this time. Some useful ones not installed by default include
git, openssh, wget, vim, zip, unzip ...

There will be 3 MSys2 shortcuts installed in the Windows start menu, they have different purposes:
* MSYS2 MSYS: administration, package instalation
* MSYS2 MINGW64: compiling with GCC, used on x86_64
* MSYS2 CLANG: compiling with Clang, used on ARM64

Ensure the correct one is used.

cpuminer-opt can now be compiled on Windows, see Compiling section below.

#### Windows integration, optional

It's possible to run cpuminer-opt from a Windows command prompt or Powershell by adding MSYS2 to the system Path environment variable otherwise it can only run from an MSYS2 terminal. FYI: https://stackoverflow.com/questions/6951938/libgmp-10-dll-is-missing

If Windows tools are preferred cpuminer-opt can be downloaded to the Windows Documents folder and accessed from MSYS2 terminal using the path `/c/users/[USER]/documents`.  The MSYS2 home directory can be accessed from Windows with `C:\msys2\home\[USER]`. 
Notepad++ and 7zip are useful Windows programs with good support for Linux file formats.

#### Errata
* Windows on ARM64 is new and may have some isues.
* Windows on ARM64 uses Clang compiler produces many warnings that can be ignored.
* Windows on ARM64 may result in cpuminer-opt segfault when starting up. Add `-DARM_WIN_HACK` to CFLAGS to workaround it.
* Windows with CPU groups enabled may produce warning logs about CPU affinity at startup. The warnings can be ignored as affinity still seems to work correctly. CPU groups is disabled in the Windows x86_64 binaries package.
* Windows on ARM does not display CPU features correctly. The SW features are correct.
* CPU temperature and frequency reports are not supported on Windows.

# Apple MacOS build environment

Apple MacOS is supported on ARM64. Older MACs with Intel x86_64 CPU is untested and not officially supported yet. However, x86_64 is supported on other OSs and and ARM64 is now suported on MacOS so it may just work already, YMMV.
This procedure is only for Apple MAC PCs that use MacOS. iPads & iPhones use IOS which isn't supported and will not work.

Setting up the build environment on MacOS does not require an AppleID or need anything from the App store. Everything is done from the Terminal.

#### Install developer command line tools

If Xcode is installed this is probably not necessary. Using Xcode to build cpuminer-opt has not been tested. The following installs Clang and other useful tools but not the full Xcode. Open a terminal and enter...

`% xcode-select --install`

#### Homebrew package manager

Install Homebrew from https://brew.sh/. Use home brew to install missing packages. On x86_64 CPUs replace `aarch64-elf-binutils' with x86_64-elf-binutils

`% brew install aarch64-elf-binutils autoconf automake ca-certificates gettext git gmp isl jansson libmpc libunistring lz4 m4 mpfr pcre2 zstd`

cpuminer-opt can now be compiled on MacOS, see compiling section below.

#### MacOS on X86_64

Setting up for ARM64 selected the Clang compiler which installed by default by Apple. Clang is also aliased as gcc so "gcc" is actually Clang.
GCC is available in Homebrew and can be used by setting the CC & CXX environment variables to point to the real gcc and g++.
On ARM64 GCC did not work so it may not work on x86_64 either and should only be attempted if Clang fails.

For x86_64 replace `aarch64-elf-binutils` with `x86_64-elf-binutils` when installing Homebrew packages.

#### Errata

* On MacOS m7m algo is not working due to problems linking gmp.
* MacOS on ARM64 Clang compiler is used which produces many warnings that can be ignored.
* MacOS on x86_64 is not yet supported, YMMV.
* MacOS on ARM64 does not display CPU features correctly. The SW features are correct.
* CPU temperature and frequency reports are not supported on MacOS.

# Compiling cpuminer-opt

At this point it's assumed the appropriate development environment has been setup for the target operating system and a command shell is open and ready to compile.

Download only from the official JayDDee github repository: https://github.com/JayDDee/cpuminer-opt/
Download the source code for latest version of cpuminer-opt. Download the tarball (.tar.gz) source file because zip does not preseve file attibutes which must be preserved to execute shell scripts. There are many ways to download the source code but the simplest that works in all cases is to use wget from the command shell:

`$ wget https://github.com/JayDDee/cpuminer-opt/archive/refs/tags/vX.Y.tar.gz`

Copy the link from a browser with X.Y pointing to the latest release.

Extract the source code.

`$ tar xvzf cpuminer-opt-X.Y.tar.gz`

Alternatively the latest version can be cloned from git.

`$ git clone https://github.com/JayDDee/cpuminer-opt.git`

####  Build cpuminer-opt

It is recomended to Build with default options, this will usually
produce the best results. Enter the cpuminer-opt directory and run:

`$ ./build.sh`

or manually:

`$ ./autogen.sh`

`$ CFLAGS="-O3 -march=native -Wall" ./configure --with-curl`

`$ make -j N`

N is the number of threads for the compiler to use. Use `-j $(nproc)` to use all CPU cores.

Some newer CPU architectures may not be defined for `-march=native` in older versions of the compiler and may not recognize new features using the default build script. It is often possible to compile the missing features to create an optimum build by manually specifying options.

Many compile tips for x86_64 in file build-allarch.sh, and for ARM64 in arbuild-all.sh.

Windows on ARM64 may crash with a segfault. Adding `-DARM_WIN_HACK` to CFLAGS and recompiling may workaround the crash.

#### Start mining.

`$ ./cpuminer -a algo -o url -u username -p password`

On Windows the executable file has a .exe extension.

# Building for Windows, the hard way

This procedure is only used to build the Windows binary release package for x86_64 and is done from a Linux environment.
It is not intended for users. 

These instructions were written specifically for Ubuntu-20.04.

It is assumed a system with Ubuntu-20.04 already available and running and the user
has enough Linux knowledge to find and install packages and follow these
instructions.

First it is a good idea to create new user specifically for cross compiling.
It keeps all mingw stuff contained and isolated from the rest of the system.

Step by step...

#### Install packages 

Install necessary packages from the distribution's repositories.

Refer to Linux compile instructions and install required packages.

Additionally, install mingw-w64.

`$ sudo apt-get install mingw-w64 libz-mingw-w64-dev`


#### Create a local library

Create a directory for libraries that need to be compiled in the next stept step.
The Suggested location is $HOME/usr/lib/

`$ mkdir $HOME/usr/lib`

#### Build libraries

The following procedure assumes Ubuntu-20.04 as the host and is the only configuration guaranteed to work.
Download and build other packages for mingw that don't have a mingw64 version available in the repositories.

Download the following source code packages from their respective and respected download locations,
copy them to $HOME/usr/lib/ and uncompress them.

curl v7.68.0: https://github.com/curl/curl/releases

gmp v6.2.0: https://gmplib.org/download/gmp/

Download the same versions as currently installed on the host. The versions listed above are for Ubuntu 20.04.

Run the following commands or follow the supplied instructions.
Do not run "make install" unless you are using /usr/lib, which isn't recommended.

Some instructions insist on running "make check". If make check fails it may still work, YMMV.

You can speed up "make" by using all CPU cores available with "-j n" where n is the number of
CPU threads you want to use.

curl:

`$ ./configure --with-winssl --with-winidn --host=x86_64-w64-mingw32`

`$ make`

gmp:

`$ ./configure --host=x86_64-w64-mingw32`

`$ make`

#### Tweak the environment.

Many of the following steps are performed automatically by winbuild-cross.sh.
This script is used to build the Windows release package. Although it was not written
for users it can help simplify compiling. If necessary edit winbuild-cross.sh to correct
any directory paths to match your environment.

If you insist on using this procedure to build a single executable this step is required everytime you login or the commands can be added to
.bashrc.

Define some local variables to point to the local library.

`$ export LOCAL_LIB="$HOME/usr/lib"`

`$ export CONFIGURE_ARGS="--with-curl=$LOCAL_LIB/curl --with-crypto=$LOCAL_LIB/openssl --host=x86_64-w64-mingw32"`

Adjust for gcc version:

`$ export GCC_MINGW_LIB="/usr/lib/gcc/x86_64-w64-mingw32/9.3-win32"`

Create a release directory and copy some dll files previously built.
This can be done outside of cpuminer-opt and only needs to be done once.
If the release directory is in cpuminer-opt directory it needs to be
recreated every time a source package is decompressed.

`$ mkdir release`

`$ cp /usr/x86_64-w64-mingw32/lib/zlib1.dll release/`

`$ cp /usr/x86_64-w64-mingw32/lib/libwinpthread-1.dll release/`

`$ cp $GCC_MINGW_LIB/libstdc++-6.dll release/`

`$ cp $GCC_MINGW_LIB/libgcc_s_seh-1.dll release/`

`$ cp $LOCAL_LIB/curl/lib/.libs/libcurl-4.dll release/`

#### Download cpuminer-opt

The following steps need to be done every time a new source package is
opened.

Download the latest source code package of cpumuner-opt to your desired
location. Downloading the tar.gz file is preferred as it preserves file permissions, specifically execute permission.

https://github.com/JayDDee/cpuminer-opt/releases

Decompress and change to the cpuminer-opt directory.


#### Compile

Create a link to the locally compiled version of gmp.h

`$ ln -s $LOCAL_LIB/gmp-version/gmp.h ./gmp.h`

`$ ./autogen.sh`

Configure the compiler for the CPU architecture of the host machine:

`$ CFLAGS="-O3 -march=native -Wall" ./configure $CONFIGURE_ARGS`

or cross compile for a specific CPU architecture:

`$ CFLAGS="-O3 -march=znver1 -Wall" ./configure $CONFIGURE_ARGS`

This will compile for AMD Ryzen.

You can compile more generically for a set of specific CPU features
if you know what features you want:

`$ CFLAGS="-O3 -maes -msse4.2 -Wall" ./configure $CONFIGURE_ARGS`

This will compile for an older CPU that does not have AVX.

If you have a CPU with more than 64 threads and Windows 7 or higher you
can enable the CPU Groups feature by adding the following to CFLAGS:

`-D_WIN32_WINNT=0x0601`

Once you have run configure successfully run the compiler with n CPU threads:

`$ make -j n`

Copy cpuminer.exe to the previously created release directory, compress and copy the release
directory to a Windows system and run cpuminer.exe from the command line.

Run cpuminer

In a command window or Powershell change directories to the unzipped release folder.
To get a list of all options:

`$ cpuminer.exe --help`

Command options are specific to where you mine. Refer to the pool's
instructions on how to set them.

