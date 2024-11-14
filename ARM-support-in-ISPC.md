Currently there are four targets and two architectures targeting ARM/AARCH64 support across Linux, Linux (custom), macOS, Android and iOS operating systems:

|               | Windows | Linux        | Linux (custom) | FreeBSD | macOS   | Android       | iOS     | PS4     | PS5     | web      |
|---------------|---------|--------------|----------------|---------|---------|---------------|---------|---------|---------|----------|
| neon-i8x16    |         | arm          | arm            |         |         | arm           |         |         |         |          |
| neon-i16x8    |         | arm          | arm            |         |         | arm           |         |         |         |          |
| neon-i32x4    |         | arm, aarch64 | arm, aarch64   |         | aarch64 | arm, aarch64  | aarch64 |         |         |          |
| neon-i32x8    |         | arm, aarch64 | arm, aarch64   |         | aarch64 | arm, aarch64  | aarch64 |         |         |          |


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
| neon-i32x4    | ARMv8 |
| neon-i32x8    | ARMv8 |


One big disadvantage of ARM support now is that there is no cpuid for ARM, so the target features and target cpu are added manually depending on passed `--cpu` flag (like `+neon`, `+vfpv3`).
Plus ISPC supports different addressing modes for ARM/AARCH64 targets.

## Comparison of different ARM architectures

Below is comparison of ARMv7, Armv8-A, ARMv8.1-A, Armv8.2-A and ARMv8.4-A. There is many more ARMv8 architectures which extends till *Armv8.8-A* but here is comparison all the platforms where were introduced features important for ISPC.

Note: In Armv8.7-A SVE2 was introduced (SVE will be covered later).

| Feature                                | ARMv7                         | Armv8-A                         | ARMv8.1-A                        | Armv8.2-A                           | Armv8.4-A                        |
|----------------------------------------|--------------------------------|---------------------------------|----------------------------------|--------------------------------------|----------------------------------|
| **Address Space**                       | 32-bit                         | 64-bit               | 64-bit                | 64-bit                   | 64-bit                |
| **Instruction Set**                    | ARM, Thumb, Thumb-2            | AArch64, AArch32       | AArch64, AArch32                 | AArch64, AArch32                    | AArch64, AArch32                 |
| **Backward Compatibility**             | No AArch64 support             | Supports AArch32                | Supports AArch32                 | Supports AArch32                    | Supports AArch32                 |
| **Registers**                          | 16 general-purpose 32-bit      | 31 general-purpose 64-bit       | 31 general-purpose 64-bit        | 31 general-purpose 64-bit           | 31 general-purpose 64-bit        |
| **Floating-Point Support**             | VFPv3/Neon                     | IEEE-compliant, 32- and 64-bit FP | Enhanced with atomic FP support | Added half-precision FP (FP16)      | FP16 support                     |
| **SIMD/Neon Support**                       | Optional                 | Mandatory    | Mandatory         | Mandatory          | Mandatory        |
| **Dot Product**                        | Not available                  | Not available                   | Not available                    | Added (Neon Dot Product)            | Neon Dot Product                 |
| **Atomic Operations**                  | Limited                        | Improved     | Enhanced (LSE)         | Enhanced (LSE)     | Enhanced (LSE) |
| **Introduced Year**                    | 2009                           | 2011                            | 2014                             | 2016                                | 2017                             |


ARMv7 support 32 bit only and ARMv8 support is is 32 and 64 bit
So it's the matter of the difference of NEON as defined in ARMv7 (32bit only) vs ARMv8 (32 and 64 bit).
Looking at the spec and Wikipedia, it's not clear for me if ARMv8 new NEON instructions are available in 32 bit mode.
This also raises the questions if we need to support ARMv7 at all. This seems to be too old and mostly irrelevant for SIMD acceleration. But, of course, this is out of scope of this PR.

Steps:
1. Deprecate armv7 support
2. Add sve targets with (sve-i32x4, sve-i32x8)
3. Implement CPUID for ARM
4. Add new devices: Cortex-A55 (low-end "little" core in a ton of medium to old SoCs for many years)
Cortex-A57 (older OoO core that is relevant for some targets)
Cortex-A78 (newer OoO core that is relevant for a newer batch of mobile SoCs)
and perhaps also Cortex-A510 or Cortex-A520 (a newer "little" core)

### 1. **Cortex-A55**
- **Instruction Set**: Armv8.2-A
- **Architecture**: 
  - 64-bit architecture with backward compatibility for 32-bit.
  - Supports **AArch64** (64-bit execution state) and **AArch32** (32-bit execution state).
  - Includes **Neon SIMD** for multimedia processing.
- **Key Features**: Supports Arm's DynamIQ technology, designed for efficient and scalable multicore configurations.

### 2. **Cortex-A57**
- **Instruction Set**: Armv8-A
- **Architecture**:
  - 64-bit architecture with full support for 64-bit and 32-bit execution.
  - Includes **AArch64** (64-bit) and **AArch32** (32-bit) modes.
  - Integrated **Advanced SIMD (Neon)** and **Floating-Point Unit**.
- **Key Features**: High-performance, out-of-order core designed for performance-focused applications.

### 3. **Cortex-A78**
- **Instruction Set**: Armv8.2-A
- **Architecture**:
  - 64-bit architecture.
  - Primarily supports **AArch64** execution state but is compatible with 32-bit software in legacy systems.
  - Enhanced **Neon SIMD** and improved **machine learning** processing capabilities.
- **Key Features**: Part of the high-efficiency Arm lineup for flagship devices with improved branch prediction and execution pipeline.

### 4. **Cortex-A510**
- **Instruction Set**: Armv9-A
- **Architecture**:
  - 64-bit-only architecture (drops support for AArch32).
  - Uses **AArch64** exclusively, aligning with a future 64-bit ecosystem.
  - Includes enhanced **Neon** and **SVE2** (Scalable Vector Extension 2) for better performance on vector operations.
- **Key Features**: Introduces significant improvements in efficiency compared to the Cortex-A55 and incorporates more modern security features.

### 5. **Cortex-A520**
- **Instruction Set**: Armv9-A
- **Architecture**:
  - 64-bit-only architecture (like the Cortex-A510).
  - Utilizes **AArch64** and integrates **SVE2** for advanced vector processing.
- **Key Features**: Focused on providing better performance-per-watt than the A510, with microarchitectural enhancements for improved power efficiency and multitasking.

### **Summary Table**

| Processor     | Instruction Set | Architecture | Key Features                                   |
|---------------|-----------------|--------------|-------------------------------------------------|
| Cortex-A55    | Armv8.2-A       | 64-bit with AArch64 & AArch32 | Efficient core, supports DynamIQ          |
| Cortex-A57    | Armv8-A         | 64-bit with AArch64 & AArch32 | High-performance core, SIMD, FP support  |
| Cortex-A78    | Armv8.2-A       | 64-bit with AArch64 & partial AArch32 | Flagship performance, improved pipeline  |
| Cortex-A510   | Armv9-A         | 64-bit-only with AArch64      | More efficient *little* core, SVE2 support|
| Cortex-A520   | Armv9-A         | 64-bit-only with AArch64      | Improved efficiency, better vector processing |

<html>
<body>
<!--StartFragment--><h3><strong>Summary of Key Differences</strong></h3>
Feature | Armv8-A | Armv8.2-A
-- | -- | --
Base Instruction Set | 64-bit and 32-bit modes | 64-bit and improved 32-bit modes
Half-Precision Floating-Point (FP16) | Not supported | Supported
RDM Instruction | Not present | Included
Memory Tagging Extension (MTE) | Not present | Optional, supported
Atomic Operations | Basic support | Enhanced
RAS Features | Basic | Improved
Security Enhancements | Standard | Enhanced with speculative execution mitigation

<!--EndFragment-->
</body>
</html>


