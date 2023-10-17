Development is begining to provide support for ARM 64 bit CPUs using the aarch64 architecture.

This is provided as source code only and may be built on native Linux or following the existing procedure subject to the modifications detailed below.

Bitcoin talk discussion thread: https://bitcointalk.org/index.php?topic=5226770.0


Requirements:

* An ARM CPU supporting AArch64
* Linux OS.

## Status

The miner compiles and runs on Raspberry Pi 4B, and compiles for all version of armv8 with our without AES and SHA2.

Development environment:
*  Raspberry Pi-4B 8 GB
*  Ubuntu (Mate) 22.04 Raspberry Pi image
*  GCC-11.4

Follow normal Linux build procedure but add "-flax-vector-conversions" to CFLAGS.

Working algos:
* sha256dt: unoptimized is working, SHA2 is enabled but untested, 4way currently disabled.
* x17: working with Cubehash linear vectorization, Shavite AES is enabled and compiles but untested, all other optimizations disabled.

Goal for next release:

* get as many algos as possible working even if optimizations need to be disabled,
* address some of the disabled optimizations,
* enable SHA2, and AES for Groestl & Echo, but they will be untested.