
# Plan Synopsis

| Work Item | Allocated Time  | Start Time | Percentage Complete | 
| --------- | --------------  | ---------- | ------------------- | 
| Discovery         | 4 weeks | 12/09/22   | 0%                  | 
| - Build CheriBSD (Morello)  |         |            |                     |
| - Build CheriBSD (RISC-V) |         |            |                     |
| - Build QEMU (Morello) |         |            |                     |
| - Build QEMU (RISC-V) |         |            |                     |
| - Install CheriBSD on Morello hardware |         |            |                     |
| - Run example tests (Morello) |         |            |                     |
| - Run example tests (QEMU) |         |            |                     |
| - Learn about capabilities / purecap |         |            |                     |
| - Refresh on Yocto MACHINE / DISTRO / architecture / toolchain |         |            |                     |
| - Start mocking up Yocto support for CHERI |         |            |                     |
| LLVM Integration  | 4 weeks | 03/10/22   | 0%                  | 
| - Creation of new architecture / MACHINE target within meta-cheri layer |         |            |                     |
| - Integration of LLVM into Yocto build toolchain |         |            |                     |
| GCC Integration   | 4 weeks | 31/10/22   | 0%                  |
| - Evaluation of how fully port of GCC can be integrated into Yocto  |         |            |                     |
| - Integration of GCC into Yocto build toolchain |         |            |                     |
| QEMU Integration  | 4 weeks | 28/11/22   | 0%                  |
| - Integration of QEMU RISC-V into Yocto build toolchain |         |            |                     |
| Test Applications | 4 weeks | 26/12/22   | 0%                  |
| -  TBD |         |            |                     |
| Testing           | 2 weeks | 09/01/23   | 0%                  |
| -  TBD |         |            |                     |
| Documentation     | 2 weeks | 23/01/23   | 0%                  |
| -  TBD |         |            |                     |


# Work Diary

| Date | Work Item | Cameron Notes | Alen Notes | 
| ------- | ------ | ------------- | ---------- |
| 13/09/2022 | Discovery | Unboxed ARM Morello board - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/morello-console/index.html()) | " " |
| 13/09/2022 | Discovery | Installing & Setting up Cheri-BSD - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/morello-install/index.html) | " " |
| 20/09/2022 | Discovery | " " | LLVM toolchain installation, testing and debugging some of the programs - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/helloworld/index.html)  
| 20/09/2022 | Discovery |" " | "installed git on the morella board for compile and run some RISC-v or cherri RISC-V programs and done sucessfully see [here](https://ctsrd-cheri.github.io/cheri-exercises/exercises/compile-and-run/index.html)"|