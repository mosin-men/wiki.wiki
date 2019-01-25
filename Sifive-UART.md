## Sifive UART
The SiFive UART is mapped at:
```
HiFive: 0x1001_3000
E31:    0x2000_0000
```

Use the following master clock frequencies for the given board:
```
HiFive: 17,422,745 Hz
E31:    32,500,000 Hz
QEMU:   10,000,000 Hz
```

This will be important when you set up the divisor for a BAUD rate of 115,200.

The formula for determining the BAUD rate is:

```
F_baud = F_in / (divisor + 1)
F_baud   -> BAUD [signaling] frequency (Hz)
F_in     -> master clock frequency     (Hz)
divisor  -> clock divisor which is entered into the divisor register.
```

Please see [UART.pdf](https://github.com/mosin-men/wiki/blob/master/UART.pdf) for information on the UART system in the RISC-V HiFive and E31 systems.