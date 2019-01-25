***
|Due|Points|Submitting|Filetypes|Available|
|---|:---:|---|---|---|
| Feb 8 by 1pm | 100 | a file upload | s and rs | Jan 21 at 1:40pm - Feb 11 at 1pm |

***

## Overview
You will be using xargo to start your operating system. Xargo runs like Cargo, except the X means "CROSS-COMPILE". You will be cross compiling using a x86-64 host to compile a riscv32imac-unknown-none-elf, which will be the target of your operating system.

RISCV-32-IMAC - This means RISC-V architecture, 32 bits, IMAC are the extensions to the ISA, listed in the RISC-V specification. I = integer, M = multiplication, A = atomic, C = compressed instructions.

## Creating Your OS

1. Using xargo, create a new project for your operating system:
```
xargo new --lib name_of_your_os
```
2. Go into the created folder.

3. Download [Xargo.toml](https://github.com/mosin-men/wiki/blob/master/Xargo.toml)

4. Add the following lines to your Cargo.toml:
```
[lib]
crate-type = ["staticlib"]
```
**NOTE:** You will be compiling all of your Rust code for your OS into a static library. Then, you will use riscv64-unknown-linux-gnu-ld to link everything together. Yes, even though we're compiling for riscv32, we're using the riscv64 linker. We specify -march=rv32imac and -mabi=ilp32 to make sure we compile for the correct ABI (ilp32 means that integers, long, and pointers are 32-bits).

4. Your Rust OS code will go into src/lib.rs. Do not change this name. This will be where all other modules are imported into your operating system. However, to boot a RISC-V system, you will start in assembly. The linker script will make sure that the functions are placed into the correct memory address.

5. Create a folder called asm. Your assembly files will go in here. Do not place anything but rust source files in src, otherwise xargo may get confused.

6. Under asm, create a file called start.S or boot.S, or something to represent your boot loader. Remember, all assembly files will be written in RV32.

## Assignment
Lab 2 requires you to write the bootloader and UART driver to be able to boot and communicate with your OS. Do not write your UART driver outside of lib.rs. We will move this later into a file, such as uart.rs.

See [Booting](./Booting) for BOOTING information.

See [Sifive UART](./Sifive-UART) for UART information.

## Compiling
You will need to create a Makefile to compile your OS. The xargo command will only compile your static library. The Makefile needs to assemble all of your .S files, and then link all of the assembly objects with your static library to create a kernel.elf file. Qemu allows you to run a .elf file, however, when we upload to the actual boards, this elf file needs to be converted into a flat binary using riscv64-unknown-linux-gnu-objcopy -O binary kernel.elf kernel.bin.

## Submission
Submit your lib.rs and start.S files.