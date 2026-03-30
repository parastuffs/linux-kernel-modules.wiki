In this tutorial, you will:
- Use module parameters.
- Manage simple internal kernel state.
- Implement periodic behaviour inside the kernel.
- Correctly clean up resources when unloading a module.

The aim is to create a virtual pocket monster living inside the kernel.
When the module is loaded, the monster is born, it receives a name and some initial state.
As time passes, it becomes hungry, loses energy and its mood can change.
When the module is unloaded, the monster disappears **cleanly** from the kernel.

There are three parts in this tutorial: 
- Part A: birth and death, load the module in the kernel, print to the log and get some parameters.
- Part B: state and evolution.
- Part C: autonomous monster, it evolves periodically.
- Bonus: `/proc` interface, expose its state in procfs.

The Makefile to use for this module is the same as the basic [hello world](https://github.com/parastuffs/linux-kernel-modules/wiki/Your-first-embedded-LKM) example.