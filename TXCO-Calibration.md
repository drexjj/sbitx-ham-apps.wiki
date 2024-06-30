# WARNING!!! NOT FOR FAINT OF HEART!! THIS COULD RUIN YOUR RADIO!! USE AT YOUR OWN RISK!!!

You can use this method to calibrate your TXCO and fine-tune your radio for a zero beat signal..

Or..

If you are custom building/repairing the sBitx and need to source a crystal elsewhere..


***



The TXCO clock frequency requires a change to **si5351v2.c** and then the application must be recompiled using ./build sbitx. You can simply adjust the clock frequency in the file and test with equipment such as a lab grade signal generator.

Line 44-46 is where to make the changes.

```console
#define PLLFREQ (xtal_freq_calibrated * PLL_N)
//int xtal_freq_calibrated = 25012725; // crystal oscillator
int xtal_freq_calibrated = 25000000; // tcxo
```
