# Linux Kernel Modules Wiki

Through these pages, you should learn how to build your own linux kernel module (LKM) for an embedded platform such as the **~redacted~**.

1. [Meet the board](https://github.com/parastuffs/linux-kernel-modules/wiki/Board-presentation).
2. [Communicate with the board](https://github.com/parastuffs/linux-kernel-modules/wiki/Board-communication).
3. [Prepare the cross-compilation toolchain](https://github.com/parastuffs/linux-kernel-modules/wiki/Cross-compilation-toolchain).

Once it's done, make your way through these applications:
1. [Build your first LKM for the board](https://github.com/parastuffs/linux-kernel-modules/wiki/Your-first-embedded-LKM).
2. [Create a monster living the kernel](https://github.com/parastuffs/linux-kernel-modules/wiki/Pocket-monster-nesting-in-the-kernel)
3. [Build a character device driver](https://github.com/parastuffs/linux-kernel-modules/wiki/Character-Device-Driver)
4. [Crypto Performance Challenge](https://github.com/parastuffs/linux-kernel-modules/wiki/Crypto-performance-challenge)
5. [Keyboard Monitor](https://github.com/parastuffs/linux-kernel-modules/wiki/Keyboard-monitor)


The following guides are not supported in the Citronics board kernel yet.
- [Control GPIOs](https://github.com/parastuffs/linux-kernel-modules/wiki/Control-GPIOs)
- [Use interrupts on GPIOs](https://github.com/parastuffs/linux-kernel-modules/wiki/GPIO-Interrupt)
- [Write on an LCD display](https://github.com/parastuffs/linux-kernel-modules/wiki/LCD-Screen)
- [Communicating with an I2C sensor](https://github.com/parastuffs/linux-kernel-modules/wiki/I2C-Temperature-Sensor)
- [Read and write data on an I2C EEPROM](https://github.com/parastuffs/linux-kernel-modules/wiki/I2C-EEPROM)
- [Timer](https://github.com/parastuffs/linux-kernel-modules/wiki/Timer-in-kernel-modules)
- Using a [cryptographic co-processor](https://github.com/parastuffs/linux-kernel-modules/wiki/I2C-Crypto-Core)

If you are stuck somewhere, check the [troubleshooting page](https://github.com/parastuffs/linux-kernel-modules/wiki/Troubleshooting).
You can find [more resources here](https://github.com/parastuffs/linux-kernel-modules/wiki/Resources).
You can **suggest updates and new topics** by submitting an [issue](https://github.com/parastuffs/linux-kernel-modules/issues).

## Open questions and paths to investigate
- Can we create a `screen` session that would directly connect to the LCD display and allow us to send it data?