One of the fundamental devices we can control using a driver is a **character device**.
By registering a device as such, we can communicate with it using basic `read` and `write` system calls.

In this first introduction, we will create a dummy device that simply store what we send it (`write`) and can spit it back upon request (`read`).

## Major and minor numbers
Devices have a major and a minor number. The former is unique to a category of devices, the latter is unique within a device group and is handled at the discretion of the group.

`/proc/devices` holds the major numbers currently in use by the OS, whilst `/usr/include/linux/major.h` lists reserved major numbers.

When creating your own device, you could simply pick an available major number, but this is **ad practice**. Your code becomes less portable (nothing guarantees your that this specific value is not reserved no another platform) and harder to maintain (what if the value you picked becomes reserved upstream in the future?).
Instead we will see how to gently ask the kernel for an available value and work with what we get.


## Device driver



## Make the device user-accessible
As the device is created from within the kernel module that requires superuser privileges to be inserted into the kernel, its access privileges are set for the `root` user:
```
TODO ls -l /dev/dummydevice
```

The not-so-clean-but-easy way is to manually change the privileges:
```
$ sudo chmod 666 /dev/dummydevice
```

The clean way to do it is a bit more intricate.


## Play with the device from CLI


## Play with the device from a C program