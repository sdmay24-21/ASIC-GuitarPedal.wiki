# Memory Controller Module
![Failed to load module level diagram](https://github.com/sdmay24-21/ASIC-GuitarPedal/blob/main/docs/images/MemoryController.drawio.png)

The memory controller controls both memory on chip and off chip (with use of an SPI controller).  It sets and gets the values from the memory related to impulse response.
\
\
For a simple delay response, the memory controller is given an impulse given by a 16 bit value (65535 max or 6.5535 seconds at 10kHz). This is multiplied by the multiplier value (multiplier[1:0]) for longer impulses with less points in between. This is implemented with a 2 bit shift register on the address.\
\
65535 with multiplier value 0 = 65535 or  6.5535 second delay\
65535 with multiplier value 1 = 131070 or  13.107 second delay\
65535 with multiplier value 2 = 262140 or  26.214 second delay\
65535 with multiplier value 3 = 524280 or 52.428 second delay\
\
The value is grabbed from memory and the impulse and multiplied by gain [7:0] and added to the buffer and held on the data_out[15:0] data line. Then it raises a flag for the control to ready the next impulse point and gain. After all the impulses the values will still be held at data_out. Finally at the start of the adc_clock the buffer (and data_out[15:0]) is erased for the next ADC value.



***

## Off CHIP

The read and write sequences are 32 clock cycles long.

![image](https://github.com/sdmay24-21/ASIC-GuitarPedal/assets/84877315/60ddfb85-8f9e-4e0d-aa35-238c14aabc68)

This means the maximum reads/writes per adc_clock is 62 (20Mhz/(32*10kHz)).
Without using SRAM on chip to compensate the maximum impulses would be 31.

***


## Inputs:
* clk - the main clock of the pedal
* adc_clock - the clock for the adc (10khz) for resetting buffer
* record - recording for looping
* loop - if should set tail to head as cycles
* off_chip_mem - if should use off chip memory
* [8:0] gain - impulse gain level
* [1:0] multiplier - depth of impulse response 
* [15:0] impulse - address to get data
* [15:0] data_in - the data into the module (from ADC)

## Outputs:
* [15:0] data_out - the output finite impulse responses signal
* ready - the flag for control to send next datum



