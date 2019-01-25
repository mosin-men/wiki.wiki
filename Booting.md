## Booting
Booting the RISC-V is the same between the HiFive and E31 core. You will need to write some assembly to get the bootloader into Rust.

1. Create a new file called start.S. This will be written purely in RISC-V assembly.
2. You will need to run off compressed instructions by using the following directive:
```
.option norvc
```
3. Create a global label called _start in the .init section:
```
.section .init
.global _start
_start:
        //RISC-V boot code goes here.
```

The bootloader needs to accomplish the following:

1. Park the non-bootstrapping HARTs. You can see which hart you're on by loading from the mhartid control register:
```
csrr     t0, mhartid
```
After the assembly code above, t0 will contain a value starting with 0 that is the "core" id. For example, for a two core system, you'll have hart ids 0 and 1.
Typically hart #0 is what you'll use as the bootloader. The rest you can put in a wfi (wait for interrupt) loops. Do not put it in a tight loop. Tight loops will cause Qemu to use a lot of processor, and the hardware will heat up.

2. Copy the data sections from SPI into RAM. This is the odd part about this SoC. The SPI contains the non-volatile "hard drive" which can run code. However, it is slow and essentially read-only. Therefore, any data section information needs to be copied over to RAM so that it can act like a true global variable.

Your LDS (linker script) contains three labels relevant to copying from SPI into RAM. You can use them in your assembly file. The linker will automatically translate them into their actual values.

**_data_lma** - This is the memory address in the FLASH memory you need to copy FROM. (LMA = load memory address)

**_data** - The start of the data section in RAM.

**_edata** - The end of the data section in RAM.

You need to copy 4 bytes at a time using lw and sw (load word and store word). You will copy 4 bytes at a time until you hit _edata.

3. Clear out the BSS section. The compiler and linker expect that the entire BSS section be the value 0. If it isn't, you may run into problems. The LDS script contains two symbols to clear out the BSS section 4 bytes at a time. Remember that zero is a 4-byte register hard-wired to 0.

**__bss_start** - The starting address of the BSS section.

**__bss_end** - The ending address of the BSS section.

You will need to store the zero register 4 bytes at a time from __bss_start up to and including __bss_end.

4. Set up interrupts, stack pointer, and jump to Rust.

Interrupts need to be set up through the mstatus register. You don't have a trap vector function, yet, so don't enable them.

Load the address of the setup Rust function into mepc (Machine Exception Program Counter). Use the mret assembly instruction to jump into the Rust code. mret is needed to load the mstatus register.

The LDS script contains the following labels:

**_sp** - The stack pointer memory address (register sp).

**__global_pointer$** - The global pointer memory address (register gp).

Information about the load machine address (LMA) from the data section can be found at the binutils: [https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html](https://sourceware.org/binutils/docs/ld/Output-Section-LMA.html)