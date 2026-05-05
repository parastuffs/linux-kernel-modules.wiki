The main SoC on the board is a [Quad-core 32-bit Qualcomm Krait 400 CPU](https://github.com/Citronics/limeboard/blob/main/docs/datasheet.md) to can go up to 2.26GHz.

To check the thermal zone in the SoC:
```bash
citro@board:~$ for i in /sys/class/thermal/thermal_zone*; do echo "$i: $(cat $i/type)"; done
/sys/class/thermal/thermal_zone0: pm8841-thermal
/sys/class/thermal/thermal_zone1: q6-dsp-thermal
/sys/class/thermal/thermal_zone10: gpu-bottom-thermal
/sys/class/thermal/thermal_zone11: pm8941-thermal
/sys/class/thermal/thermal_zone2: modemtx-thermal
/sys/class/thermal/thermal_zone3: video-thermal
/sys/class/thermal/thermal_zone4: wlan-thermal
/sys/class/thermal/thermal_zone5: cpu0-thermal
/sys/class/thermal/thermal_zone6: cpu1-thermal
/sys/class/thermal/thermal_zone7: cpu2-thermal
/sys/class/thermal/thermal_zone8: cpu3-thermal
/sys/class/thermal/thermal_zone9: gpu-top-thermal
```

The main zones that will be of interest to us thus are 5 through 8, the cpu* thermal zones. For example, we can keep an eye on `cpu1` by calling `watch -n 0.1 "cat /sys/class/thermal/thermal_zone6/temp"`

Knobs to play with:
- CPU affinity
- Find a way to disable some cores
- Use Neon instructions
- Change the frequency management policy: `/sys/module/cpufreq/parameters/default_governor`

To monitor CPU frequency, first enable its tracing:
```bash
echo 1 | sudo tee /sys/kernel/tracing/events/power/cpu_frequency/enable
```

The default CPU governor is conservative:
```bash
citro@board:~/LKM/vault$ cat /sys/module/cpufreq/parameters/default_governor 
conservative
```

Note that we reuse the same IV for multiple encryptions. **This is highly cryptographically insecure**, but fine for benchmarking.

## Tasks
- [ ] Add the maximum temperature recorded in the `stats` file, so that you can better evaluate how close you got from the threshold.
- [ ] The benchmark should be stopped if we reach the threshold temperature on any core.
- [ ] Get the highest possible score.

## Strategies
- Global load regulation based on temperature: when the maximum temperature gets too high, make the running threads sleep.
- Local load regulation: make threads sleep based on the temperature of the core they are running on.
- Change the duty cycle of the computation load.
- Anticipate thermal inertia.

## Limitations and unknown at the moment
- Why don't we have a `cpufreq` subfolder in `/sys/devices/system/cpu/cpu*/`, even though the parameter `CONFIG_CPU_FREQ=y` is baked into the kernel? Without it, we don't have control over the CPU governor.
- Why can't we manage which CPU is online, even though `CONFIG_HOTPLUG_CPU=y` is active in the kernel? It should be in `/sys/devices/system/cpu/cpu*/online`, allowing us to disable some core, lowering the power dissipation, potentially increasing the frequency of the remaining cores.
- The read operation on a procfs interface is not atomic, there could be race conditions on the information we see. Not a significant problem at this level, as it's mainly for debug and coarse monitoring purposes.

## Resources and references
- https://www.thomas-krenn.com/en/wiki/Setting_of_CPU_Governor_under_Linux
- https://xdaforums.com/t/ref-guide-sabers-guide-on-cpu-governors-i-o-schedulers-and-more.3048957/
- [Kthread API](https://c-pointers.com/LinuxDeviceDriver/basic_ldd/chapter2_kthreads/p2_bindKthread.html#p2-bindkthread-4)
- [Thermal zone Sysfs API](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)
