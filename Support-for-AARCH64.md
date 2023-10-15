Development is begining to provide support for ARM 64 bit CPUs using the aarch64 architecture.

This is provided as source code only and may be built on native Linux or on Windows using MingW/MSys by following the existing procedure subject to he modifications detailed below.

Bitcoin talk discussion thread: https://bitcointalk.org/index.php?topic=5226770.0


Requirements:
* An ARM CPU supporting AArch64
* Linux OS.

## Status

The miner compiles and runs on Raspberry Pi 4B but only produces rejects. It's a start but there's a lot of work to do. Stay tuned

Status of optimizations:

* all variations of blake have linear and parallel vectorization
* all variations of sha256 have parallel and HW accelerated optimizations
* algorithms that use shavite have AES HW acceleration
* algorithms that use luffa or cubehash have linear vectorization

x86_64 optimizations disabled for ARM:

* aes is disabled for Groestl, Echo, and fugue.
* Simd (the hash function, not the CPU feature) linear vectorization is disabled
* Yespower, yescrypt, neoscryptscrypt & argon2d optimizations are disabled

