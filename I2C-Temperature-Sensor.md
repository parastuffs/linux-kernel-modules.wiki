This module is for a `MCP9801` temperature sensor from Microchip. Keep the [documentation](https://ww1.microchip.com/downloads/en/devicedoc/21909d.pdf) at hand, you will need it to understand how it works.

## Understanding the `MCP9801`



## Wiring up the sensor



## Talking with the sensor from CLI

```sh
debian@beaglebone:~$ dmesg | grep i2c
[    0.276502] omap_i2c 4802a000.i2c: bus 1 rev0.11 at 100 kHz
[    0.278104] omap_i2c 4819c000.i2c: bus 2 rev0.11 at 100 kHz
[    1.261980] i2c /dev entries driver
[    1.567326] input: tps65217_pwr_but as /devices/platform/ocp/44e0b000.i2c/i2c-0/0-0024/tps65217-pwrbutton/input/input0
[    1.569461] omap_i2c 44e0b000.i2c: bus 0 rev0.11 at 400 kHz

debian@beaglebone:~$ i2cdetect -l
i2c-1   i2c             OMAP I2C adapter                        I2C adapter
i2c-2   i2c             OMAP I2C adapter                        I2C adapter
i2c-0   i2c             OMAP I2C adapter                        I2C adapter

debian@beaglebone:~$ i2cdetect -y -r 2
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- 4e -- 
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- -- 
debian@beaglebone:~$ i2cget -y 2 0x4e
0x17
debian@beaglebone:~$ i2cget -y 2 0x4e
0x1b
```



## Writing an LKM for the sensor




A code example can be found [in the repository](https://github.com/parastuffs/linux-kernel-modules/blob/main/LKM/i2c_MCP9801/i2c_MCP9801.c).


## Going further and challenges
- Add a callback to write data on the device. For example, allow the user to change the configuration of the sensor.


## Resources
- [Kernel I2C API](https://docs.kernel.org/driver-api/i2c.html)
- [BBB SRM](https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SRM_C.pdf)
- [MCP9801 datasheet](https://ww1.microchip.com/downloads/en/devicedoc/21909d.pdf)
- [Embedded Linux Wiki](https://elinux.org/EBC_I2C)
- [Let's code a Linux Driver - 7: BMP280 Driver (I2C Temperature Sensor)](https://www.youtube.com/watch?v=j-zo1QOBUZg)
