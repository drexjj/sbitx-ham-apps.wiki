# WARNING!!! NOT FOR FAINT OF HEART!! THIS COULD RUIN YOUR RADIO!! USE AT YOUR OWN RISK!!!

You can use this method to calibrate your TXCO and fine-tune your radio for more accurate RX/TX.

Or..

If you are custom building/repairing the sBitx and need to source a crystal elsewhere..


***

MAKE A BACKUP OF THIS FILE FIRST BEFORE CHANGING IT!!!


The TXCO clock frequency requires a change to **si5351v2.c** (for V2 and V3 radios) and then the application must be recompiled using **./build sbitx**. You can simply adjust the clock frequency in the file and test with equipment such as a lab grade signal generator.

Line 44-46 is where to find the code that needs adjustment.

```console
#define PLLFREQ (xtal_freq_calibrated * PLL_N)
//int xtal_freq_calibrated = 25012725; // crystal oscillator
int xtal_freq_calibrated = 25000000; // tcxo
```

**int xtal_freq_calibrated = 25000000; // tcxo** is the exact line you need to change.

This is in HZ, so 25000000 is 25 MHZ. Your XTAL might be off by 20 Hz or so in either direction.

To adjust this for a deviation of 20 Hz, enter 25000020 or 24999980 and retest.
