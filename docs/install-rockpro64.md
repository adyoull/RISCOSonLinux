# RockPro64

Use **`riscos-rockpro64.img.xz`**. It's the generic image with U-Boot for
the RockPro64 added (Debian's `u-boot-rockchip` 2025.01, board
`rockpro64-rk3399`), so the board starts it with nothing else installed.

This image is new and **not yet confirmed on a RockPro64**: please report
how it goes. The Pinebook Pro, which has the same RK3399 chip, runs the
generic image.

## Installing

1. Write the image to a microSD card (or an eMMC module) of 4 GB or more
   with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) ("Use
   custom") or [balenaEtcher](https://etcher.balena.io).
2. Put it in the RockPro64, connect a screen to HDMI, a USB keyboard and
   mouse, and Ethernet if you have it, and power on. It starts straight
   into the RISC OS desktop, running natively on the RK3399's cores.

## If it doesn't start

The RK3399 looks for its boot loader in **SPI flash first**, then eMMC,
then the SD card:
- **Nothing in SPI flash** (as delivered): the card's U-Boot runs. Fine.
- **A recent U-Boot in SPI flash** (Tow-Boot, or Debian's, Armbian's or
  Manjaro's): that one runs instead. It usually finds the card's
  `EFI/BOOT/BOOTAA64.EFI` itself, so the card still starts.
- **An old or vendor U-Boot in SPI flash** that doesn't: hold the
  RockPro64's recovery/SPI-disable jumper as its documentation describes,
  or erase the SPI flash, so the card's U-Boot is used.
- **An eMMC module with another system on it** comes before the SD card:
  remove it while trying the card.

A serial console (1,500,000 baud on the GPIO header's UART) shows U-Boot's
messages if nothing appears on the screen.

## What should work

The generic image's kernel has the RK3399's drivers: HDMI, Gigabit
Ethernet, USB 2 and 3, the PCIe slot (NVMe drives), SD and eMMC, HDMI
sound and the analogue output, and the fan. RISC OS's discs, network and
sound work as on the other machines. Updates keep it current like any
other image.
