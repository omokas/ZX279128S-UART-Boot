
# zx279128s UART Boot

This project is aimed at reverse engineering the boot modes of zx279128s CPU used by recent ZTE routers and repeaters and goes through details of how UART boot works with this CPU and possible uses.




## Boot Modes


<img width="862" height="819" alt="uart_boot_datasheet" src="https://github.com/user-attachments/assets/ecadc7e7-dad0-45ee-af24-468945b435a3" />



From the datasheet we can see that **SSP0_FS0** and **SSP0_TXD** lines are responsible for setting **STRAP_BOOT_MODE1** and **STRAP_BOOT_MODE0** bits respectively.


| Boot Mode  | STRAP_BOOT_MODE1 | STRAP_BOOT_MODE0 |
| ---------- | ---------------- | ---------------- |
| UART Boot  | 0                | 0                |
| NAND Flash | 0                | 1                |
|  SPI NOR   | 1                | 0                |
|  SPI NAND  | 1                | 1                |

## UART Boot example - H3601P (Vodafone GR)

This device is equipped with a **TSSOP48 NAND FLash S34ML01G200TF100** so the **STRAP_BOOT_MODE1** has been set to **0** and **STRAP_BOOT_MODE0** has been set to **1**. 

<img width="612" height="720" alt="STRAP_BOOT_MODE1_resized" src="https://github.com/user-attachments/assets/8e12de56-fb22-4755-beb0-727550868081" />
<img width="612" height="720" alt="STRAP_BOOT_MODE0_resized" src="https://github.com/user-attachments/assets/c25597ec-b768-4479-8be2-cd098c4588b1" />


The modification that needs to be done is change **STRAP_BOOT_MODE0** from **1** to **0**



## UART Boot example - H3621P (PPC GR)

This device is equipped with a **SPI NAND Flash HeYangTek HYF1GQ4UTACAE** so both **STRAP_BOOT_MODE1** and **STRAP_BOOT_MODE0** has been set to **1**.

<img width="612" height="720" alt="UARTBOOT2" src="https://github.com/user-attachments/assets/637c933c-fbbc-41f7-9eb9-a26b1d799623" />
<img width="612" height="720" alt="UARTBOOT1" src="https://github.com/user-attachments/assets/802c61ac-d8df-42b8-86b0-8fcf48da9b5e" />

The modification that needs to be done is change both **STRAP_BOOT_MODE1** and **STRAP_BOOT_MODE0** from **1** to **0**

## Usage

By booting the device in UART Boot mode the BootROM of the device exposes a shell over UART with the following command set.

<img width="400" height="124" alt="image" src="https://github.com/user-attachments/assets/19f04702-7764-49d0-a8aa-4798cd39c4b1" />
<br/><br/>


### BootROM dumping 

By executing **```r 0 1000```** you get a printed output of the BootROM of the device 

<img width="581" height="545" alt="image" src="https://github.com/user-attachments/assets/a1fc0feb-3064-4617-9e4d-154850769cbc" />


### NAND dumping

The U-Boot shipped with these devices ZTE has disabled the serial output.<br/>
To perform SPI NAND or NAND dumping you must first load Stage1 bootloader for your device from UART via X-Modem and then load the patched U-Boot image.
By using the patched U-Boot which enables serial output and bypasses the password set by ZTE (Boot4128s!) you can dump the SPI NAND or NAND chip of your device.<br/><br/>

### Booting firmware images to RAM

In order to boot a firmware image you must first load Stage1 bootloader for your device from UART via X-Modem and then load the patched U-Boot image. 
You can load any firmware image from U-Boot to RAM so you can test OpenWRT or modded ZTE firmware without risking of bricking the device before flashing it.






