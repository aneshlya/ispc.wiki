## Existing ARM support in ISPC

Currently there are four targets and two architectures targeting ARM/AARCH64 support across Linux, Linux (custom), macOS, Android and iOS operating systems:

|               | Windows | Linux        | Linux (custom) | FreeBSD | macOS   | Android       | iOS     | PS4     | PS5     | web      |
|---------------|---------|--------------|----------------|---------|---------|---------------|---------|---------|---------|----------|
| neon-i8x16    |               | arm          | arm            |         |         | arm           |         |         |         |          |
| neon-i16x8    |               | arm          | arm            |         |         | arm           |         |         |         |          |
| neon-i32x4    | aarch64       | arm, aarch64 | arm, aarch64   |         | aarch64 | arm, aarch64  | aarch64 |         |         |          |
| neon-i32x8    | aarch64       | arm, aarch64 | arm, aarch64   |         | aarch64 | arm, aarch64  | aarch64 |         |         |          |


Here is a list of devices which ISPC supports:

| Device Name    | ARM/AArch Architecture     | Key Features                                       |
|----------------|----------------------------|----------------------------------------------------|
| Cortex-A9      | ARMv7-A                    | NEON, VFPv3                                       |
| Cortex-A15     | ARMv7-A                    | NEON, VFPv4                                       |
| Cortex-A35     | ARMv8-A                    | AArch64, NEON, VFPv4                              |
| Cortex-A53     | ARMv8-A                    | AArch64, NEON, VFPv4                              |
| Cortex-A57     | ARMv8-A                    | AArch64, NEON, VFPv4                              |
| Apple A7       | ARMv8-A                    | 64-bit, NEON, VFPv4                               |
| Apple A10      | ARMv8.1-A                  | 64-bit, NEON, AES, SHA-1, SHA-256, FP16 support   |
| Apple A11      | ARMv8.2-A                  | 64-bit, NEON, AES, SHA-1, SHA-256, FP16, Dot Product |
| Apple A12      | ARMv8.3-A                  | 64-bit, NEON, AES, SHA-1, SHA-256, FP16, Dot Product |
| Apple A13      | ARMv8.4-A                  | 64-bit, NEON, AES, SHA-1, SHA-256, FP16, Dot Product, SM3, SM4 |
| Apple A14      | ARMv8.4-A                  | 64-bit, NEON, AES, SHA-1, SHA-256, FP16, Dot Product, SM3, SM4 |

Below is correlation between ISPC targets and ARM architectures:

|ISPC target    | ARM/AArch Architecture     |
|---------------|---------------------------|
| neon-i8x16    | ARMv7 |
| neon-i16x8    | ARMv7 |
| neon-i32x4    | ARMv8-A |
| neon-i32x8    | ARMv8-A |

## Comparison of different ARM architectures

Below is comparison of ARMv7, Armv8-A, ARMv8.1-A, Armv8.2-A, ARMv8.4-A, and ARMv9-A. There are additional ARMv8 architectures, extending up to Armv8.8-A, but this comparison includes only the platforms where key features relevant to ISPC were introduced.

| Feature                                | ARMv7                         | Armv8-A                         | ARMv8.1-A                        | Armv8.2-A                           | Armv8.4-A                        | ARMv9-A                        |
|----------------------------------------|--------------------------------|---------------------------------|----------------------------------|--------------------------------------|----------------------------------|----------------------------------|
| **Address Space**                      | 32-bit                         | 64-bit and 32-bit               | 64-bit and 32-bit                | 64-bit and 32-bit                   | 64-bit and 32-bit                | 64-bit                         |
| **Instruction Set**                    | ARM, Thumb, Thumb-2            | AArch64, AArch32                | AArch64, AArch32                 | AArch64, AArch32                    | AArch64, AArch32                 | AArch64                         |
| **Backward Compatibility**             | No AArch64 support             | Supports AArch32                | Supports AArch32                 | Supports AArch32                    | Supports AArch32                 | No AArch32                     |
| **Registers**                          | 16 general-purpose 32-bit      | 31 general-purpose 64-bit       | 31 general-purpose 64-bit        | 31 general-purpose 64-bit           | 31 general-purpose 64-bit        | 31 general-purpose 64-bit       |
| **Floating-Point Support**             | VFPv3/Neon                     | IEEE-compliant, 32- and 64-bit FP | Enhanced with atomic FP support | Added half-precision FP (FP16)      | FP16 support                     | FP16 support                    |
| **SIMD/Neon Support**                  | Optional Neon                       | Neon                       | Neon                        | Neon, SVE (optional)                          | Neon, SVE (optional)                        | Neon, SVE/SVE2                       |
| **Dot Product**                        | Not available                  | Not available                   | Not available                    | Added (Neon Dot Product)            | Neon Dot Product                 | Neon Dot Product                |
| **Atomic Operations**                  | Limited                        | Improved                        | Enhanced (LSE)                   | Enhanced (LSE)                      | Enhanced (LSE)                   | Enhanced (LSE)                  |
| **Introduced Year**                    | 2009                           | 2011                            | 2014                             | 2016                                | 2017                             | 2020                             |

## SVE

Following the development of the Neon architecture extension, which has a fixed 128-bit vector length for the instruction set, Arm designed the Scalable Vector Extension (SVE) as a next-generation SIMD extension to AArch64. SVE allows flexible vector length implementations with a range of possible values in CPU implementations. The vector length can vary from a minimum of 128 bits up to a maximum of 2048 bits, at 128-bit increments. The SVE design guarantees that the same application can run on different implementations that support SVE, without the need to recompile the code. 

SVE introduces the following key features:

* Scalable vectors
* Per-lane predication
* Gather-load and scatter-store
* Speculative vectorization
* Horizontal and serialized vector operations

LLVM supports scalable vector types through vscale, which lets you declare types that adapt to the hardware’s actual vector width.

For instance, in LLVM IR, int `<vscale x 4 x i32>` means the following:
* vscale: Indicates that the vector is scalable, meaning its length can vary based on the hardware. vscale is resolved at runtime by the hardware based on its supported vector length.
* 8: Represents the "base" number of elements for the vector, which will be scaled by vscale.
* i16: Each element in the vector is a 16-bit integer.

## Limitations of Current ARM support in ISPC

1. A major drawback of ARM support currently is the lack of a cpuid equivalent for ARM, meaning target features and CPUs must be added manually based on the --cpu flag (e.g., +neon, +vfpv3). This approach does not guarantee that the specified feature is actually supported on the hardware.
2. Currently, targets only utilize the basic capabilities of ARMv8-A, with no support for double-precision, FP16, dot product, or other features introduced in later ARMv8 versions. GameDev tests show that, on average, neon-i32x8 performs 30-40% faster than the generic target; however, in some cases, it can be up to 9 times slower.
3. It appears that ISPC supports both AArch64 and AArch32. However, the differentiation between AArch64 and AArch32 intrinsics relies on a RUNTIME macro, which is poorly designed and limits extensibility.

## Steps to improve ARM support in ISPC:
1. Detect available features on ARM automatically
2. Establish a clear mapping between ISPC targets and corresponding ARM hardware generations.
3. Add missing target specific implementations (fp16, doubles, atomics, dot product) for targets that support them.
4. Resolve performance issues in comparison to generic target
5. Add new SVE/SVE2 targets (sve-i32x4, sve-i32x8, sve2-i32x4, sve2-i32x8). ISPC vector widths maps to "base" SVE width. vscale is managed by HW.
6. Deprecate armv7 support 
7. Add new devices: 

| Processor     | Instruction Set | Architecture | Key Features                                   |
|---------------|-----------------|--------------|-------------------------------------------------|
| Cortex-A55    | Armv8.2-A       | 64-bit with AArch64 & AArch32 | low-end "little" core in a ton of medium to old SoCs for many years          |
| Cortex-A57    | Armv8-A         | 64-bit with AArch64 & AArch32 | older OoO core that is relevant for some targets  |
| Cortex-A78    | Armv8.2-A       | 64-bit with AArch64 & partial AArch32 | Flagship performance, newer OoO core that is relevant for a newer batch of mobile SoCs  |
| Cortex-A510   | Armv9-A         | 64-bit-only with AArch64      | SVE/SVE2 support*|
| Cortex-A520   | Armv9-A         | 64-bit-only with AArch64      | SVE2 support* |

* Note: While the Cortex-A520 supports SVE2 instructions they have a fixed 128-bit vector length for SVE2. This means that vscale is fixed at 1 for this core.

8. One more idea is to tune ISPC optimization pipeline for ARM (in a way it's done in LLVM).