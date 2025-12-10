# Welcome to the `r557-sdk` wiki!
This wiki, along with the accompanying SDK, aims to demonstrate, explain, and provide tools for programmers to work with the R557 fingerprint scanner (the device is called the R557 Fingerprint Module in the documentation). 

## Contents (primary)
1. Overview of the R557 Peripheral Module;
2. Overview of the R557 Interfaces;
3. Overview of the Official Documentation for the R557 from the Manufacturer;
4. Overview of the R557 System Instructions;
5. Overview of the R557 Fingerprint Instructions;
6. Overview of the Standard Sequence of Actions for the R557 to Read, Save, and Verify a Fingerprint.

## Description and foreword
I decided to reiterate the obvious so that if the user doesn't understand, no one will scold me:
`r557-sdk` provides access to a library of functions and associated structural models (structures, some preprocessor directives) in the C programming language for working with the R557 module  
(note: As of December 10, 2025, there is no code in the repository `r557-sdk` because the code for this repository is a "secondary" project within the primary project, `stm32_pk`. Now that I've finished `stm32_pk`, I can move on to the SDK. For now, I've decided to start writing documentation without uploading the source code yet. I think I'll be able to find time soon to extract the R557 code from the `stm32_pk` project);  
  
The SDK doesn't offer any hardware solutions (and the hardware nuances that need to be taken into account when working directly with the R557 will be described later). I just thought that maybe someone would decide that some additional hardware is needed to run the SDK code, so I decided to write that no, nothing else is needed (except for a board with a microcontroller with the R557, of course);  
  
The SDK author wrote the SDK itself with the following parameters:  
| Tool type | Tool name (name of tool or filename) | Tool version | 
| ------ | ------ | ------ | 
| Operating system | Windows 11 Pro | 25H2 | 
| IDE | Keil µVision 5 | V5.21.0.0 | 
| Keil toolchain | MDK-Lite | V5.21 | 
| C compiler | Armcc.exe | V5.06 (update 3) |
| Assembler | Armasm.exe | V5.06 (update 3) |
| Linker/locator | ArmLink.exe | V5.06 (update 3) |
| Library manager | ArmAr.exe | V5.06 (update 3) |
| Hex converter | FromElf.exe | V5.06 (update 3) |
| Dialog DLL | DCM.DLL | V1.13.8.0 |
| Target DLL | STLink\ST-LINKIII-KEIL_SWO.dll | V2.0.18.0 |
| Dialog DLL | TCM.DLL | V1.14.14.0 |  

## Afterword  
As mentioned earlier in the note to the first item on this list, the SDK code is currently (as of December 10, 2025) a secondary project for my main project, `stm32_pk`. Therefore, if you see any fragments in the SDK code that should refer to other functionality (functionality of the `stm32_pk` project), you can submit a pull request to have these errors corrected. I will correct such inaccuracies myself as soon as possible.  
  
