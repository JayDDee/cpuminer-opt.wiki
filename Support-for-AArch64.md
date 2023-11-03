Development is begining to provide support for ARM 64 bit CPUs using the aarch64 architecture.

This is provided as source code only and may be built on native Linux or following the existing procedure subject to the modifications detailed below.

Bitcoin talk discussion thread: https://bitcointalk.org/index.php?topic=5226770.0

Requirements:

* An ARM CPU supporting AArch64
* Linux OS.

## Status

**cpuminer-opt-23.6 is released, all users should upgrade**

Changes from v23.5 are **highlighted**.

2 way parallel hash will be implemented on aplicable algorithms for NEON and will also benefit x86_64 CPUs without AVX2.

Development environment:
*  Raspberry Pi-4B 8 GB
*  Ubuntu Mate 22.04 Raspberry Pi image
*  GCC-11.4

Compile with:

`$ ./arm-build-sh`

The only change from build.sh is the addition of "-flax-vector-conversions" to CFLAGS. The compiler will remind you if you forget.
Specific achitectures and features can be compiled using examples in armbuild-all.sh.

The miner compiles and runs on Raspberry Pi 4B, and compiles for all version of armv8 with our without AES or SHA2 or both.

What works:
* All algorithms except Verthash and Hodl should be working.
* Allium, Lyra2z, Lyraz330, Argon2d are fully optimzed for NEON, Allium also for AES untested.
* Yespower, Yescrypt, **Scrypt, ScryptN2** are fully optimized, SHA is enbabled but untested.
* **Sha256dt, Sha256t, Sha256d are fully optimized**, SHA is enabled but untested.
* X17 is the only X* to be optimized in this release.
* MinotaurX is partially optimized.
* AES & SHA2 are enabled but untested
* stratum+ssl and stratum+tcp are working, GBT is untested but expected to work.
* CPU and SW feature detection and reporting is working, algo features in progress, CPU brand not yet implemented.
* CPU temperature and clock frequency is working.
* cpu-affinity & threads are working.

Known problems:
* No detection of CPU model, default info displayed.
* detection of AES and SHA CPU extensions is not working
* No detection of ARM architecture minor version number.
* NEON may not be displayed in algo features for some algos that may support it.
* Algos may show support for NEON even if it's disabled or not yet implemented.
* AES & SHA2 are enabled but untested. Susequent testing has shown sha2 has a bug that caused 50% rejects, aes work for shavite but nit Groestl or Echo,
* Several parallel hash functions are disabled on ARM although they work on x86_64. 
* X17, MinotaurX are partially optimized.
* Blake256, Blake512, Blake2s, Blake2b N-way parallel hash not working, using linear when possible, unoptimzed otherwise.
* Simd: Multiple issues with NEON, using unoptimized. 
* Luffa: NEON not working, using unoptimized
* Fugue: Multiple issues with NEON & AES, using unoptimized.
* SWIFFTX: Multiple issues with NEON,using unoptimized.
* Algos not mentioned have either been deferred or have not been analyzed. They may or may not work on ARM.

Short term plan:

New: get it to build and work on Mac using Clang. There appear to be 3 issues that may or may not be raleted and may be covering up other underlying issues.
* gmp is missing. there' doesn't seem to be a gmp package available for MacOS. This requires disabling m7m on MacOs. This shsould be a straight forwward workaround but it seems to cause other problems on all OS.
* aclocal is missing, need to install automake but neew to install homebrew first.
* An error trying to link a non existant include library "yes/include". There is no reference to this library in any cpuminer code, it seems to appear from nowhere in the config logs, and since the library doesn't exist, the build fails. This only happens on MacOS. It seems to be related to jansson which has its own config and make files. There are no direct references to yes/include. The name is suspicious, is it a truncation of yescrypt or did some string manipulation create it from one of the many "yes" strings that exist for handling yes/no conditions?

Until these issues are resolved MacOS isn't supported.

Continue fixing parallel hash functions for x17 before propagating them to the rest of the X family.
Figure out what's going on with verthash.
Extend suport to x21s, x22i, x25x.
Add support for the short algos like skein2, keccak, blake2s, etc.
Complete any other work needed to bring parity with SSE2.
Test AES & SHA , HW permitting.
Performance testing.

Medium term:

Find NEON optimization opportunities that exploit it's architecture and instruction set.
Apply lessons learned to x86_64.

Long term:

ARM SVE
x86_64 AVX10
RISC-V

Some notable observations about the problems observed:

Verthash is a mystery, it only produces rejects on ARM even with no targtetted code, only compiled C. The same C source works on x86_64 but not on AArch64. Tried with -O3 & -O2. In all other cases falling back to C was always successful. Verthash data file creation and verification work.

There are a few cases where translating from SSE2 to NEON is diffiult or the workaround kills performance. NEON, being RISC, has no microcode so no programmable shuffle instruction. The only shuffling I can find is sub-vector word & sub-word bit, shift, rotate & reverse. Notably SSE2 can't do bit reversal but can shuffle bytes any which way.

Multiplications are implemented differently, particularly widening multiplcatiom where the product is twice the bit width of the souces.
X86_64 operates on lanes 0 & 2 while ARM operates on lanes 0 & 1 of the source data. In effect x86_64 assumes the data is pre-widened and discards lanes 1 & 3 leaving 2 zero extended 64 bit source integers. With ARM the source arguments are packed into a smaller vector and the product is widened to 64 bits upon multiplication:

`uint64x2_t = uint32x2_t * uint32x2_t`

Most uses are the x86_64 dormat requiring a workaround for ARM.

NEON has some fancy load instructions that combine load with another oeration like byte swap. These may provide optimizatins that SSE can't.
Exploring these is part of the longer term plans once the existing problems are solved and ARM code is up to he same level of optimization level as x86_64. 

NEON has no blend instruction but can emulate one compatible with x86_64 blendv using boolean algebra, but not very efficiently.

