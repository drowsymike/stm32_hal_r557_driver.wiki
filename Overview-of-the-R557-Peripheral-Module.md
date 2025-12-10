# Introduction
## Discription
[R557 biometric authentication peripheral hardware module with software interoperability](https://github.com/leftboardcuttenstring/r557_sdk/blob/main/doc/r557_fingerprint_module_user_manual.pdf) (hereinafter referred to as the fingerprint scanner R557 or simply R557) is a device developed by [Hangzhou Grow Technology Co., Ltd](en.hzgrow.com)  
  
The device is essentially a composite one, and consists of the following blocks (not including the power supply/logic piping block/circuit, etc.; I couldn't find a lot of the device in the product catalog on the manufacturer's website, so I'm describing what I see directly on my module): a [GD32FFRPTGU6](https://www.lcsc.com/datasheet/C712539.pdf) microcontroller (manufacturer: [GigaDevice Semiconductor Inc.](https://www.gigadevice.com/)), secondary blocks of 9VKB chips (an internet search for this name didn't lead to anything) and AH6018G (the case of the chip itself is scratched, so maybe it says something else)  
  
Among other things, the module is equipped with at least three LEDs, which serve as indicators of the module's successful operation. (The programmer cannot change the operation of these LEDs, as their operation is defined at the API level of the microcontroller built into the module. You cannot change the firmware of the GD32FFRPTGU6 controller chip)  
  
To summarize, the following table can be compiled, showing the module's components:  
Note: The SDK author is not responsible for the failure of their code on different hardware. This means that if your module (and I fully admit this) uses a different microcontroller with, for example, a different amount of memory, then the SDK code may not work correctly (or at all)  
| Characteristic | Discrption | Additional links | 
| ------ | ------ | ------ | 
| Manufacturer | Hangzhou Grow Technology Co., Ltd | [Manufacturer website (EN)](en.hzgrow.com), [Manufacturer website (CHI)](hzgrow.com), [List of company's products](en.hzgrow.com/product/12/) | 
| Model name | R557 | None | 
| Module's user manual | [User manual for R557](https://github.com/leftboardcuttenstring/r557_sdk/blob/main/doc/r557_fingerprint_module_user_manual.pdf) | None | 
| Central programmed block | GD32FFRPTGU6 | [Datasheet for GD32FFRPTGU6](https://www.lcsc.com/datasheet/C712539.pdf) |
  
# Operating principle and device's structure
## Brief description of the general operating principle
The official documentation doesn't say anything about the module's internal structure or its operating principle. However, it is known that the R557 (to which the documentation and this wiki pertain) is a capacitive scanner - that is, a scanner whose basic operating principle is to measure the changing capacitance of certain "capacitors," so to speak. The overall charge pattern of many such "capacitors" can provide a general picture of the finger's surface. [More details](https://habr.com/ru/articles/116458/?ysclid=mj00nslu8p502779860)  
  
## Device's memory organisation
Note: You can find out the amount of memory available for storing fingerprints by executing the `FingerPrint_ReadSysPara` function. For more details see the page `Overview of the R557 System Instructions`  
  
According to the user manual for the R557 module, all memory can be divided into two types: volatile and nonvolatile. Non-volatile memory includes all flash memory (i.e., essentially the flash memory of the host microcontroller - in my case, a GD32FFRPTGU6). Volatile memory is the device's own buffers, which store temporary or intermediate data. Both volatile and non-volatile memory are erasable, writable, readable, and rewritable.  
  
The relationship "memory area - memory area size - memory type" can be represented in a table
| Memory area | Memory size | Memory type |
| ------ | ------ | ------ |
| Fingerprint library (flash-memory) | May differ from module version | Non-volatile |
| Image buffer | 768 bytses | Volatile |
| Character buffer (two of it) | 768 bytes | Volatile |

## In what formats and objects does the module store data?
The relationship "file type - location - file size - description" can be presented in the form of a table:
| File type | Description | File size | Location | 
| ------ | ------ | ------ | ------ | 
| Template | An already scanned fingerprint file. Just stores, and you can match with it (searching for a fingerprint scan in the library happens just like comparing the newly scanned finger with templates) | 768 bytes | Fingerprint library (flash-memory) | 
| Image | An image of a freshly scanned finger (that is, rough data). You can only process that - turn it into a character file | 768 bytes | Image buffer | 
| Character file | Data that was obtained by processing the Image file | 384 bytes| Character buffer | 