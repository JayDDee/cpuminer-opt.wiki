Compiling cpuminer-opt from source code requires a different environment depending on the operating system used. Once the environment has been created the actual compile procedure is the same for all supported architectures and operating systems. 

# Linux build environment

The following is based on Ubuntu and should also apply to other Debian based Linux distributions. Fedora and other distributions have different package managers and may have slightly different package naming. Some packages may have separate runtime and development versions of the same package. Ensure the development or source code versions versions are installed.

Make sure you have the basic development packages installed. Here is a good start:

http://askubuntu.com/questions/457526/how-to-install-cpuminer-in-ubuntu

Install any additional dependencies needed by cpuminer-opt. The list below
are some of the ones that may not be in the default install and need to
be installed manually. There may be others, read the compiler error messages,
they will give a clue as to the missing package.

The following command should install everything you need on Debian based
distributions such as Ubuntu. 

`
$ sudo apt-get install build-essential automake libcurl4-openssl-dev libjansson-dev libgmp-dev zlib1g-dev git
`

# Windows build environment

cpuminer-top is compiled on Windows using MSys2 and MinGW64. This installs a Linux-like environment where cpuminer-opt can be compiled and run on a Windows computer. MS Visual Studio is not supported.
CPUS based on the x86_64 architecture (Intel & AMD) require Windows-7 64bit and newer. ARM64 CPUs require Windows-11 or newer.

#### Install MSys2 MinGW64

Download and install the latest version of msys2-x86_64 from https://www.msys2.org/. The x86_64 installer will install MSys2 on ARM64 CPUs as well as x86_64.

Update packages and install the mingw toolchain but leave the MSYS2 MSYS window open at the end to install more packages in the next step.

There will be 3 MSys2 shortcuts installed in the start menu, they have different purposes: administration, GCC compiling and Clang compiling.
Each shortcut will open a Linux like command shell. Use the appropriate shell for the appropiate functions.
X86_64 will use the "Msys2 MinGW64" shell to compile with GCC while ARM64 will use the "MSys2 Clang" shell.

Install the following additional packages required for compiling cpuminer-opt

`$ pacman -S autotools libcurl-devel mingw-w64-x86_64-curl gmp-devel jansson-devel openssl-devel zlib-devel`

Other desired packages can also be installed at this time. Some useful ones not installed by default include
git, openssh, wget, vim, zip, unzip ...

#### Update system Path variable (optional)

Add MSYS2 to the system Path environment variable to allow cpuminer-opt to run from a Windows terminal,
otherwise it can only run from an MSYS2 terminal. FYI: https://stackoverflow.com/questions/6951938/libgmp-10-dll-is-missing

If Windows tools are preferred cpuminer-opt can be downloaded to the Windows Documents folder and accessed from MSYS2 MinGW-w64 terminal using the path /c/users/[USER]/documents. Notepad++ and 7zip are useful Windows programs with good support for Linux file formats. The MSYS2 home directory can be accessed from Windows with C:\msys2\home\[USER]. 

#### Errata
* Windows on ARM64 is new and may have some isues.
* MacOS on ARM64 use Clang compiler produces many warnings that can be ignored.
* Windows on ARM64 may result in cpuminer-opt segfault. A workaround is documented in the compiling section below.
* Windows with CPU groups enabled may produce affinity warnings at startup. The warnings can be ignored as affinity still seems to work correctly.
* Windows on ARM does not display CPU features correctly. The SW features are correct.
* CPU temperature and frequency reports are not supported on Windows.

# Apple MacOS build environment

Apple MacOS is supported on ARM64. Older MACs with x86_64 is untested and not officially supported yet. However, X86_64 is supported on all other OSs and and AM64 is now suported on MACOS so it may just work already.YMMV

Setting up the build environment on MacOS does not require an ApplID or need anything from the App store.

#### Homebrew package manager

Download and install Homebrew from https://brew.sh/.

From a terminal use Homew to install packages:

`% brew install aarch64-elf-binutils autoconf automake ca-certificates gettext git gmp isl jansson libmpc libunistring lz4 m4 mpfr pcre2 zstd`

For x86_64 replace "aarch64-elf-binutils" with "x86_64-elf-binutils".

#### Errata
* On MacOS m7m algo is not working due to problems linking gmp.
* MacOS on ARM64 Clang compiler is used which produces many warnings that fcan be ignored.
* MacOS on x86_64 is not yet supported, YMMV.
* MacOS on ARM64 does not display CPU features correctly. The SW features are correct.
* CPU temperature and frequency reports are not supported on MacOS.

# Compiling cpuminer-opt

At this point it's assumed the appropriate development environment has been setup for the target operating system and a command shell is open and ready to compile.

Download the source code for latest version of cpuminer-opt. "tar.gz" format files are preferred because zip does not preseve file attibutes.
There are many ways to download the source code but the simplest that works in all cases is to use wget from teh command shell:
Download only from the official JayDDee github repository: https://github.com/JayDDee/cpuminer-opt/

`$ wget https://github.com/JayDDee/cpuminer-opt/releases/tag/vX.Y`

Replace "X.Y" with latest version.

Extract the source code.

`$ tar xvzf cpuminer-opt-X.Y.tar.gz`

Alternatively the latest version can be cloned from git.

`$ git clone https://github.com/JayDDee/cpuminer-opt.git`

####  Build cpuminer-opt

It is recomended to Build with default options, this will usuallly
produce the best results.

`$ ./build.sh`

or manually:

`$ ./autogen.sh`

`$ CFLAGS="-O3 -march=native -Wall" ./configure --with-curl`

`$ make -j N`

N is the number of threads for the compiler to use.

Some newer CPU architectures may not be defined for "-march=native" in older versions of gcc and may not recognize new features using the default build script. It is often possible to compile an optimum build by manually specifying options.

For example Ryzen 7000 uses "-march-znver4" but is not yet supported as of gcc-12. It can be compiled with gcc-11 by using "-march=znver3 -mavx512f -mavx512dq -mavx512bw -mavx512vl"

Intel Alderlake removed support for AVX512 and is therefore not compatible with Rocketlake or Icelake. "march=alderlake" is supported in gcc-11, otherwise use the Skylake architecture, no additional options are needed.

New Intel Xeon CPUs are likely compatible with Rocketlake & Icelake builds if not directly supported by the compiler. Although Cascadelake is an HEDT architecture it doesn't include VAES and SHA which are included on all new CPUs and used by cpuminer-opt. YMMV.
 
Many examples for various desktop CPU architectures can be found for x86_64 in file build-allarch.sh, and for ARM64 in arbuild-all.sh.

Windows on ARM64 may crash with a segfault. Adding "-DARM_WIN_HACK" to CFLAGS and recompiling may workaround the crash.

#### Start mining.

`$ ./cpuminer -a algo -o url -u username -p password`

On Windows the file has the .exe extension.



# Building for Windows, the hard way

This procedure is only used to build the Windows binary release package and is done from a Linux environment.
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

$ cpuminer.exe --help

Command options are specific to where you mine. Refer to the pool's
instructions on how to set them.

# Building on ARM

Linux is currently supported. MacOS & Windows can use a Linux VM, host must be a compatible ARM CPU with AArch64. Use the Linux build procedure with the following modifications:

Add `-flax-vector-conversions` to CFLAGS, or use `./arm-build.sh`.
AES and SHA2 will automatically be compiled if the CPU supports them or they can be selected manually. See armbuild-all.sh for examples.

cpuminer-opt-24.7 adds support for ARM CPUs running Windows 11. Use the "Building for Windows, the easy way" procedure with noted changes.