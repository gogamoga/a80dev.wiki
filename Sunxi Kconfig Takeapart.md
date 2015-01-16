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