I am running cpuload on an Altera Cyclone V SoC FPGA wiith dual core ARM Cortex A-9's. I included it in the rootfs via selecting the option to include it in "make menuconfig." If I run "cpuload -c 0" it reports the same output as when I run "cpuload" with no options. How can I see the loading for CPU0 and CPU1 (one at a time is fine)? Is this supported? I am running Linux version 3.13.0.

Any clues would be helpful!

