mach-sunxi/Kconfig
------------------
```
config ARCH_SUN9I
      bool "Allwinner A15 smp socs(sun9i)"
      select ARM_GIC
      select CPU_V7
      select HAVE_SMP
      select SUNXI_TIMER
      select COMMON_CLK
      select CLKDEV_LOOKUP
      select NEED_MACH_IO_H
      select MIGHT_HAVE_CACHE_L2X0
      select PINCTRL
      select PINCTRL_SUNXI
      select ARCH_REQUIRE_GPIOLIB

      help
        Allwinner A15 smp socs
    endchoice
```

```

#
# Select the wafer with sun9i
#
if ARCH_SUN9I
choice
  prompt "Select the wafer with arch sun9i"
  default ARCH_SUN9IW1
  help
   Select the wafer with arch sun9i

config ARCH_SUN9IW1
  bool "Allwinner xxx SOCs(sun9w1)"
  help
    Allwinner xxx SOCs
endchoice
config SUN9I_CCI
  bool "Cache Coherent Interconnect support"
  depends on ARCH_SUN9I
  default n
  help
    Enable Cache Coherent Interconnect support
config DRAMFREQ_RESERVE_MEM
  bool "Reserve dramfreq memory at first & middle 4K"
  depends on ARCH_SUN9I && DEVFREQ_DRAM_FREQ
  default n
  help
    Enable dramfreq reserve mem support
endif

```

```
#
# Select the chip with wafer sun9iw1
#
if ARCH_SUN9IW1
choice
	prompt "Select the chip with wafer sun9iw1"
	default ARCH_SUN9IW1P1
	help
	 Select the chip with wafer sun9iw1

config ARCH_SUN9IW1P1
	bool "Allwinner xxx chip(sun9w1p1)"
	help
	  Allwinner xxx chip
endchoice
endif
```