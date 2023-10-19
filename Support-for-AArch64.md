Development is begining to provide support for ARM 64 bit CPUs using the aarch64 architecture.

This is provided as source code only and may be built on native Linux or following the existing procedure subject to the modifications detailed below.

Bitcoin talk discussion thread: https://bitcointalk.org/index.php?topic=5226770.0


Requirements:

* An ARM CPU supporting AArch64
* Linux OS.

## Status

Work is continuing but progress is slow. 2 way parallel hash will be implemented on aplicable algorithms for NEON and will also benefit x86_64 CPUs without AVX2.

Development environment:
*  Raspberry Pi-4B 8 GB
*  Ubuntu (Mate) 22.04 Raspberry Pi image
*  GCC-11.4

Follow normal Linux build procedure but add "-flax-vector-conversions" to CFLAGS.

Uncommited changes:

The miner compiles and runs on Raspberry Pi 4B, and compiles for all version of armv8 with our without AES and SHA2.

Things that have been tested to work:
* sha256dt: unoptimized is working, SHA2 is enabled but untested, 4way currently disabled.
* x17: working with Blake 2way, Keccak 2way and Cubehash linear vectorization, Shavite AES is enabled and compiles but untested, all other optimizations disabled.
* m7m: unoptimzed is working, SHA2 is enabled but untested.
* stratum+ssl is working
* CPU and SW feature detection and reporting is working, algo features in progress, CPU brand not implemented.
* CPU temperature and clock frequency is working.

Known problems:
* Argon2d: problems with widening multiplication
* Simd: Problem with algebraic shift right and widening multiplication, x* reduced performance. 
* SWIFFTX: Algebraic shift right and widening multiplication, X22i & x25x performance further reduced.
* Yespower, Yescrypt: widening multiplication issue.

Goal for next release:

* get as many algos as possible working even if optimizations need to be disabled,
* address some of the disabled optimizations,
* enable SHA2, and AES for Groestl & Echo, but they will be untested.