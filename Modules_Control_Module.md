# Control Module
![Failed to load module level diagram](https://github.com/sdmay24-21/ASIC-GuitarPedal/blob/main/docs/images/Control.drawio.png)

This module controls the memory controller and compression inputs by taking in the trim values of the potentiometers.

## Inputs:
* clk - the main clock of the pedal
* adc_clock - the sample rate clock for the adc (10khz)
* Input Trim 1 - potentiometer input 1
* Input Trim 2 - potentiometer input 2
* Input Trim 3 - potentiometer input 3
* Input Trim 4 - potentiometer input 4

## Outputs:
* mem_to_comp - Set the mux to have memory go to compression (default is input to compression without memory)
* [15:0] thres - the threshold point of compression (Compression)
* [15:0] slope - the slope after the compression point (Compression)
* record - recording for looping (Memory Controller)
* loop - if should set tail to head as cycles (Memory Controller)
* off_chip_mem - if should use off chip memory (Memory Controller)
* [15:0] delay_reverb - the delay time or the time in-between for reverb (Memory Controller)
* [15:0] gain - impulse gain level (Memory Controller)
* [15:0] impulses - depth of impulse response (Memory Controller)
* [15:0] data_in - the data into the module (Memory Controller)