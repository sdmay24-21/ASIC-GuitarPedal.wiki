# Memory Controller Module
![Failed to load module level diagram](https://github.com/sdmay24-21/ASIC-GuitarPedal/blob/main/docs/images/MemoryController.drawio.png)

## Inputs:
* clk - the main clock of the pedal
* adc_clock - the sample rate clock for the adc (10khz)
* record - recording for looping
* loop - if should set tail to head as cycles
* off_chip_mem - if should use off chip memory
* [15:0] delay_reverb - the delay time or the time in-between for reverb
* [15:0] gain - impulse gain level
* [15:0] impulses - depth of impulse response 
* [15:0] data_in - the data into the module

## Outputs:
* [15:0] data_out - the output finite impulse responses signal



