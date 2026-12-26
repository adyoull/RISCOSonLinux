# How RISC OS on Linux works

This page explains the layers in standard terms (HAL, driver, daemon,
system call), with the source files so that each point can be checked.

- RISC OS source paths are in the ROM's source: the
  [`riscos-5.31-source`](https://github.com/adyoull/riscos-linux/tree/riscos-5.31-source)
  branch of riscos-linux (Timothy Baldwin's
  [Linux port](https://github.com/TimothyEBaldwin/RISC_OS_Linux_Source),
  merged with RISC OS Open's 5.31).
- The Linux side is in [riscos-linux](https://github.com/adyoull/riscos-linux)
  (`images/fe/` for init and the rol- programs, `modules/` for the RISC OS
  modules).

## The short version

The RISC OS sources build for several machine types: RPi (the BCM2835
build) for the Raspberry Pi, and others. One of them is **Linux**. For that
machine type, the "hardware" under the HAL is the **Linux ABI**:

| On a Raspberry Pi | On the Linux machine type |
|---|---|
| The CPU's reset jumps into the ROM | Linux's `exec()` loads the ROM and starts it at the HAL's entry point |
| The HAL programs hardware registers | The HAL makes Linux system calls |
| Interrupts from the interrupt controller | Linux signals |
| Devices | File descriptors |
| The kernel writes page tables | The kernel maps memory files with `mmap` |

Most of the ROM is RISC OS Open's code built for that machine type. What
is specific to Linux:

- the HAL;
- the kernel's memory management (`s/Linux`, `c/LinuxC`, Linux branches in
  `s/ChangeDyn`) and its exception entry (SWI, IRQ and abort paths through
  a virtual CPU state);
- a header (`hdr/CPU/PVOps`) that turns privileged mode changes into HAL
  calls, used by the kernel and about two dozen source files in other
  modules (Wimp, TaskWindow, FileSwitch, DeviceFS, Buffers, PortableHAL,
  SoundDMA, FPEmulator, BASIC, Debugger, ZeroPain, the C library);
- modules for Linux only: IXSupport (which provides IXFS), SocketKVM, a
  replacement Internet module that implements the Socket SWIs on Linux
  sockets, and CryptRandom.

The images also have their own Linux kernels, with two small patches for
speed ([below](#swis)). Without them the HAL uses the standard ways
(seccomp, then ptrace), which are slower.

```
 RISC OS programs and modules (RISC OS Open's, unchanged)
 RISC OS kernel (Linux memory manager, virtual processor modes)
 HAL for the Linux machine type                 NativeSupport (patches
 IXFS, SocketKVM, Internet, LinuxAudio, USBLinux   privileged code)
 ------------------- one Linux process, user mode -------------------
 rol-fb (screen, keyboard, mouse)   rol-snd (sound)    rol-netd (network set-up)
 rol-cmd (Linux commands)           rol-usbd (USB devices and discs)
 ------------------------ Linux kernel ------------------------------
 Linux's drivers: GPU (DRM/KMS), ALSA, network, USB, discs
 ------------------------- the hardware -----------------------------
```

## The ROM

The HAL's first bytes are an ELF header (`mixed/Linux/HAL/s/Top`). Three
PT_LOAD program headers map the HAL's code (r-x), the HAL's read-write data
(rw) and the rest of the ROM (r-x) at its ROM address. So Linux's `exec()`
is the "reset": Linux loads the image and jumps to the ELF entry point,
which is the HAL's start-up code. From there RISC OS starts as it always
does (`RISCOS_Start`, given a HAL descriptor). There is no emulated machine
around it.

## What the HAL uses in place of hardware

- **Memory:** each Wimp slot and most dynamic areas are a memfd, mapped
  with `mmap(MAP_SHARED|MAP_FIXED)` at RISC OS's addresses. Growing or
  shrinking an area maps it again (kernel, `c/LinuxC`). A physical memory
  pool keeps its pages in one memfd; sparse areas are anonymous memory.
  Where the native kernel writes page tables, this one
  (`MEMM_Type = "Linux"`) makes `mmap` calls.
- **Timers:** POSIX `timer_create(CLOCK_MONOTONIC)` with `SIGEV_SIGNAL`.
  Overruns are counted, so RISC OS gets the right number of ticks
  (`mixed/Linux/HAL/c/Main`).
- **Device interrupts:** each device's file descriptor gets `F_SETOWN`,
  `F_SETSIG` (signal 41) and `O_ASYNC`, so Linux sends a signal when it has
  data. The handler uses the file descriptor in the signal as the IRQ
  number.
- **Exceptions:**
  - SIGSEGV and SIGBUS become a data abort (a prefetch abort if the fault
    is at the program counter);
  - SIGILL becomes an undefined instruction (on a standard kernel, this is
    how the FPA emulator gets its instructions);
  - SIGSYS becomes a SWI ([below](#swis)).
- **Interrupt masking:** the processor state RISC OS can't have in user
  mode is kept in a "vcpu" structure: a virtual mode and interrupt-mask
  byte, and banked r13, r14 and SPSR for every mode. The flags stay in the
  real CPSR. If RISC OS has IRQs "disabled", the signal handler only marks
  the IRQ pending; it is taken when RISC OS enables them again.

## SWIs

This describes RISC OS running natively (no QEMU).

A RISC OS SWI and a Linux system call are the same instruction (SVC). At
start-up the HAL installs a seccomp-BPF filter:
- a system call from one address (`__PVirt_LinuxSyscall`, in the HAL), or
  from Linux's kuser helper page, goes through to Linux;
- one from anywhere else returns `SECCOMP_RET_TRAP`, so Linux raises
  SIGSYS, and the handler enters RISC OS's SWI handler in virtual SVC mode.

Without seccomp it falls back to ptrace. On a standard kernel a SWI costs
2.4 µs on a Raspberry Pi 4.

The images' kernels have a small patch, the fast SWI entry
(`prctl PR_RISCOS_SWI`). It sends RISC OS's SVCs straight to its SWI
handler, without seccomp or a signal: 745 ns. A second patch does the same
for FPA instructions (500,000 instructions: 27 cs → 6 cs). On top of that,
NativeSupport rewrites the ROM's busiest SWI sites into branches to stubs
that enter RISC OS's SWI vector without entering Linux at all.

Native RISC OS on the same Pi takes 162 ns, so there is still a gap.

## Privileged code

This also describes RISC OS running natively.

RISC OS runs as a Linux process in user mode, so its SVC and IRQ modes are
virtual. The ROM was built to call HAL routines (PVOps) where it would use
MSR CPSR and the like. Code loaded from disc wasn't, so NativeSupport scans
each module as it starts, and each piece of code as
OS_SynchroniseCodeAreas announces it. It rewrites privileged instructions:
- MSR CPSR and CPS become UDF, with an index into a table of the original
  instructions; the SIGILL handler then does what the original did,
  through the PVOps routines;
- MRS CPSR becomes a branch to a small stub.

Anything saved to a file (OS_File, OS_GBPB) is written with the original
words, so tools such as the DDE still make correct binaries. In memory the
patched words stay.

## Where QEMU comes in

Only on processors that can't run 32-bit ARM (AArch32) code, such as Apple
Silicon. There it is a patched `qemu-arm`: QEMU 8.2.2 in *linux-user* mode
(built with `--target-list=arm-linux-user --disable-system`). That is a CPU
instruction translator inside a Linux process: no machine model, no
devices, no display.
- Under QEMU, the HAL uses a QEMU SWI hook instead of seccomp, and QEMU
  carries out the privileged instructions itself (NativeSupport does
  nothing there).
- By default the image tests whether the processor runs 32-bit ARM code,
  and uses QEMU only if it can't. So a Raspberry Pi 3, 4 or 5, a Zero 2 W
  or the Dev Kit runs without QEMU.
- On a Mac, Linux itself runs in a UTM (QEMU) virtual machine. Display
  Manager then shows the virtual monitor's name, "QEMU", from its EDID; on
  a Pi it shows the monitor's own name.

## Drivers

Linux's kernel drivers drive the hardware. RISC OS's modules are clients
of Linux's system call interface and device files. One SWI,
`IXSupport_LinuxSyscall`, makes a raw Linux system call.

- **Files:** IXFS is a RISC OS filing system on the POSIX file calls.
- **Network:** the Socket SWIs are Linux's BSD sockets. There is no RISC OS
  network driver.
- **Sound:** LinuxAudio is a HAL audio device (API 3, like the Pi's
  BCMSound) for RISC OS Open's own SoundDMA. It writes each buffer to a
  FIFO. rol-snd, a Linux process, reads it and plays it through ALSA's
  kernel interface (`/dev/snd/pcmC[n]D[n]p` ioctls, no alsa-lib),
  resampling if needed.
- **Screen, keyboard and mouse:** rol-fb is the parent process that starts
  the ROM. It has a Unix socket to RISC OS's SocketKVM module (Timothy's
  protocol, since extended): mode changes, the palette, the pointer and the
  keyboard LEDs one way; keys, the mouse and window resizes the other. The
  screen dynamic area is a memfd like any other: SocketKVM passes its file
  descriptor over the socket (`SCM_RIGHTS`) and rol-fb maps it
  `MAP_SHARED`, so both see the same pages. rol-fb compares it row by row
  and copies the rows that changed to a DRM/KMS dumb buffer (fbdev if there
  is no DRM). Input comes from evdev.
- **USB:** USBLinux implements RISC OS's USBDriver on usbfs
  (`/dev/bus/usb`). rol-usbd gives RISC OS the devices Linux has no driver
  for.
- **System jobs:** RISC OS runs as an ordinary Linux user, so jobs that
  need root go to daemons through request files:
  - rol-cmd (`/riscos/cmd`): runs a command, with a pty for terminals;
  - rol-netd (`/riscos/net`): DHCP, wpa_supplicant, nftables, OpenVPN;
  - rol-usbd: mounts removable discs (`/riscos/mediactl` to eject them).

## The rol- programs

They are the link between RISC OS and Linux. In Linux terms they are
daemons (rol-netd, rol-snd, rol-cmd, rol-usbd) and a front end (rol-fb):
ordinary Linux processes beside RISC OS, not part of the HAL or of RISC OS
itself.

They also keep work off RISC OS's core. RISC OS is a single Linux process,
so it runs on one core at a time, while Linux runs these processes, and its
own network, USB and file-cache work, on the other cores at the same time.
That includes work native RISC OS doesn't need (copying changed screen
rows; resampling sound for cards that can't play RISC OS's rate), which is
why it is done away from RISC OS's core.

## Who wrote what

- **Timothy Baldwin:** the HAL, IXFS, SocketKVM, the Internet module and
  the seccomp SWI mechanism (parts of them have been changed since).
- **RISC OS on Linux** (Andrew Youll, written with Claude): NativeSupport,
  VFPSupport, LinuxAudio, USBLinux, the kernel patches, init and the rol-
  programs.

## Limits

- It isn't faster than native RISC OS at work that keeps the processor
  busy: RiscOSM draws a map in 30 s against 17 s natively (measured with
  the fast SWI entry; later changes not yet timed).
- It can't use hardware features that only privileged code can reach.
- Some file operations are faster only because of Linux's file cache:
  opening a file is 20× faster, and reading cached data runs at 4.4 GB/s.
  Listing a directory is 7.6× slower.

The figures, and what each is compared with, are in
[What RISC OS on Linux adds to his port](what-we-added.md#speed-measured).

Copyright (c) 2026 Andrew Youll. MIT licence (see LICENSE).
