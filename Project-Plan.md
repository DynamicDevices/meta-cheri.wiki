
# Plan Synopsis

| Work Item | Allocated Time  | Start Time | Percentage Complete | 
| --------- | --------------  | ---------- | ------------------- | 
| Discovery         | 4 weeks | 12/09/22   | 70%                  | 
| - Build CheriBSD (Morello)  |          |      ✔      |         100%            |
| - Build CheriBSD (RISC-V) |         |      ✔      |          100%           |
| - Build QEMU (Morello) |         |      ✔      |           100%          |
| - Build QEMU (RISC-V) |         |     ✔       |            100%         |
| - Install CheriBSD on Morello hardware |         |      ✔      |         100%            |
| - Run example tests (Morello) |         |      ✔      |         100%            |
| - Run example tests (QEMU) |         |      ✔      |          100%           |
| - Learn about capabilities / purecap |         |    ✔        |          100%           |
| - Research on Linux/Android for Morello |         |      ✔      |          100%         |
| - Get Android building successfully  |           |            |          70%           |
| Update legacy Yocto Work         | 4 weeks | 10/10/22   | 70%                  | 
| - Build image for Morello FVP using older Yocto stuff |         |      ✔      |          100%         |
| - Running image built from Yocto in Morello FVP  |           |      ✔      |          100%           |
| - Get Morello BSP built for Morello |           |      ✔      |          100%           |
| - Get image running on Morello hardware  |           |      ✔      |          0%           |
| - Refresh on Yocto MACHINE / DISTRO / architecture / toolchain |         |     ✔       |          100%           |
| - Start mocking up Yocto support for CHERI |         |            |          10%           |      
| GCC and/or LLVM Integration   | 4 weeks | 09/11/22   | 0%                  |
| - Evaluation of how fully port of GCC/LLVM can be integrated into Yocto  |         |            |                     |
| - Integration of GCC into Yocto build toolchain |         |            |                     |
| - Integration of LLVM into Yocto build toolchain |         |            |                     |
| Target support  | 4 weeks | 07/12/22   | 0%                  |
| - Deployment onto and boot of Morello board |         |            |                     |
| - Simulated target - integration of QEMU (ARM/RISC-V?) support into Yocto build toolchain |         |            |                     |
| Yocto Recipe Support and Testing | 4 weeks | 04/01/23   | 0%                  |
| -  Determine useful Yocto recipe exemplars to support |         |            |                     |
| -  Support NGINX web server |         |            |                     |
| -  Start building Wiki reference page to CHERI buildable recipes |         |            |                     |
| -  Create "CHERI world" build test image for future CI use |         |            |                     |
| -  More recipes supported [TBD] |         |            |                     |
| CI Automation | 1 week | | 01/02/23   | 0%                  |
| -  Add CI workflows for GitHub Actions |         |            |                     |
| -  Run Yocto test framework in CI |         |            |                     |
| Test Cases | 1 week | | 07/02/23   | 0%                  |
| -  Develop example Yocto test cases for CHERI enabled applications |         |            |                     |
| -  Run Yocto test cases in CI |         |            |                     |
| Demonstrations | 1 week | | 14/02/23   | 0%                  |
| -  Demonstrate handling an expoit with NGINX |         |            |                     |
| -  Demonstrate [TBD] |         |            |                     |
| Documentation | 1 week | | 21/02/23   | 0%                  |
| -  Final write up of meta-cheri outputs achieved |         |            |                     |
| -  Development of Presentation covering meta-cheri support |         |            |                     |

* We are aiming at this point to have a `meta-cheri` layer we can submit for "Yocto Project Compatible" Accreditation.

# Stretch Goals

- support remote development (including booting) on Morello board

# Work Diary

| Date | Work Item | Cameron Notes | Alen Notes | 
| ------- | ------ | ------------- | ---------- |
| 13/09/2022 | Discovery | Unboxed ARM Morello board - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/morello-console/index.html) | " " |
| 13/09/2022 | Discovery | Installing & Setting up Cheri-BSD - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/morello-install/index.html) | " " |
| 20/09/2022 | Discovery | " " | LLVM toolchain installation, testing and debugging some of the programs - see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/helloworld/index.html)  
| 20/09/2022 | Discovery |" " | installed git on the Morello board for compile and run some RISC-V or Cheri RISC-V programs and done successfully see [here](https://ctsrd-cheri.github.io/cheri-exercises/exercises/compile-and-run/index.html)|
| 20/09/2022 | Discovery |" " | build QEMU (Morello) see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/building/index.html)
| 20/09/2022 | Discovery |" " | build QEMU (RISC-V) see [here](https://ctsrd-cheri.github.io/cheribsd-getting-started/building/index.html)
| 21/09/2022 | Discovery | Gathering & Categorising resources related to the project in 'Resources' wiki page | " "
| 21/09/2022 | Discovery | Researching into Linux/Android & how to get it up and running on Morello hardware | " "
| 21/09/2022 | Discovery | Preparations for building Android for Morello | " "
| 26/09/2022 | Discovery | " " | syncing the source code to fetch the software stack sources.  see [here](https://git.morello-project.org/morello/docs/-/blob/morello/release-1.3/user-guide.rst)|
| 26/09/2022 | Discovery | " " | building the software stacks see [here](https://git.morello-project.org/morello/docs/-/blob/morello/release-1.3/user-guide.rst)|
| 26/09/2022 | Discovery | " " | Morello Platform Model and Android stack walkthrough. This video provides an overview of setting up a Morello Development environment for Android. It demonstrates: install of the Morello Platform model (FVP); clone and build of the software stack and execution of the binaries. see [here](https://www.morello-project.org/resources/morello-platform-model-and-android-stack-walkthrough/)|
| 26/09/2022 | Discovery | " " | A documentation for the firmware components to built with Yocto bitbake and Android 10 built with native Android build system. Included the commands for the Board Support Package Stack with Poky distribution. It includes the steps to build the host executables and required toolchains. Steps for baking Images from unstaged source code see [here](https://git.morello-project.org/morello/docs/-/blob/da0198115d5b11bc14a2b3b84b80e0057b174924/user-guide.rst)|
| 27/09/2022 | Discovery | " " | Installed all the required packages for building the bitbake and android system|
| 27/09/2022 | Discovery | " " | Tried to build the Board Support Package Stack with Poky distribution but getting some errors while running "MACHINE=morello-fvp DISTRO=poky . ./conf/setup-environment-morello" |
| 28/09/2022 | Discovery | Set up build environment on Ubuntu 18.04 Virtual Machine as had errors building on 22.04. Should be able to get Android built for Morello SoC, will also try for FVP (fixed virtual platform) | " " |
| 30/09/2022 | Discovery | Some builds are failing with strange errors each time. I have tried building for fvp/SoC with the filesystem set to  android-nano See [here](https://git.morello-project.org/morello/docs/-/blob/morello/release-1.3/user-guide.rst#id11). I have also tried building with platform = SoC and filesystem = busybox however this errors out with "'stdio.h' file not found" tracing back to the test Morello purecap applications such as 'morello-helloworld.c'. Looking for information to fix this error.| " " |
| 04/10/2022 | Discovery | Working through [this](https://github.com/cap-tee/cheri-docs/blob/main/morello/AndroidOnMorello/BuildingMorelloAndroid/BuildingAndroidOnMorello.md) guide for downloading and building Android on Morello FVP. This has proved tough due to random errors. There is a problem with my 'bsp' folder not containing the right files/structure (it should have folders such as bitbake, conf etc...) I have asked in Cheri-CPU slack for help with this problem. | " " |
| 05/10/2022 | Discovery | After getting a response on Slack, it seems there was an [update](https://git.morello-project.org/morello/manifest/-/commit/0845f5d33cfbe8606b696b8ba080e00764f3d0f3) of the build system which is unfortunate as there's lots of outdated documentation. Will continue with building Android for FVP using 'up-to-date' version. | " " |
| 11/10/2022 | Discovery | Reverted to older build system which uses Yocto do get a good understanding of where progress was made. Forum post created to gather more information on where this was up to. Got the old build system up and running and successfully built a Morello FVP image. | " " |
| 18/10/2022 | Discovery | Modified BSP which we built using Yocto and release 1.1 and made it compatible to boot on Morello. However, this is not CHERI aware at the minute. | " " |
| 19/10/2022 | Discovery |  | " " |