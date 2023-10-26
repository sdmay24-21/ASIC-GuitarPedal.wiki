# Compression Module
![Failed to load module level diagram](https://github.com/sdmay24-21/ASIC-GuitarPedal/blob/main/docs/images/Compression.drawio.png)

## Inputs:
clk - the main clock of the pedal\
adc_clock - the sample rate clock for the adc (10khz)\
[15:0] thres - the threshold point of compression\
[15:0] slope - the slope after the compression point\
[15:0] data_in - the data into the module

## Outputs:
[15:0] data_out - the output compressed signal
