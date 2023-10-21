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

The miner compiles and runs on Raspberry Pi 4B, and compiles for all version of armv8 with our without AES or SHA2 or both.

What works:
* Working wth NEON: Argon2d, Yespower, Yescrypt, Power2b, m7m. SHA2 is untested.
* Sha256dt: unoptimized is working, SHA2 is enabled but untested, 4way is disabled.
* Blake2s: Linear SIMD is working, 4 way parallel is not.
* x17: partially optimized is working with Blake linear SIMD, Keccak 2way and Cubehash linear SIMD. Shavite AES is enabled and compiles but untested. All other optimizations are disabled.
* stratum+ssl and stratum+tcp are working, GBT is untested.
* CPU and SW feature detection and reporting is working, algo features in progress, CPU brand not yet implemented.
* CPU temperature and clock frequency is working.
* cpu-affinity & thhreads are working.

Known problems:
* CPU model only shows "ARM"
* NEON may not be represented in algo features for some algos that support it.
* Algos may show support for NEON even if it's disabled or not yet implemented.
* Sha256 & Sha512 Parallel N-way are disabled. They work on X86_64. 
* Blake256, Blake512, Blake2s, Blake2b N-way parallel hash not working.
* Simd: Multiple issues with NEON, using unoptimized version, affects X* algos performance. 
* SWIFFTX: Multiple issues with NEON, affects X22i & X25X.
* Lyra2 algos including allium, phi2, X22i & X25X are not working.
* 2-way 64 bit parallel hash development is in progress.

Goal for next release:

* get as many algos as possible working even if optimizations need to be disabled,
* address some of the disabled optimizations,
* enable SHA2, and AES for Groestl & Echo, untested.