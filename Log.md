# Log

## Sun, July 5, 2015
Imported the VRAM code I worked on two weaks ago: created ega and graphics apps.
Graphics app can now map more than one page.

## Fr, July 3, 2015
Got some keyboard code working: created keyboard and keyboard2 apps.

## Thu, July 2, 2015
Reviewed platsupport library; tried to understand code for serial device/console.
Started to look at how keyboard is handled in RefOS.

## Wed, July 1, 2015
Created the helloworld app in the sel4test repo. Created the seL4Tron repo.

## Tue, June 30, 2015
Read up on some special git and Makefile features. My RefOS pull request got merged! Nice! 

## Mon, June 29, 2015
Read up on some special git and Makefile features. Tried to better understand the build system.

## Sun, June 28, 2015
Forked refOS and dependent repos; submitted a pull request.

## Sat, June 27, 2015
Installed and experimented with camkes. Started to review the camkes manual.

## Fr, June 26, 2015
Read RefOS document and started to review source code. Also submitted an "issue" about the compile errors.

## Thu, W1, June 24, 2015
QEMU cannot handle VBE in multiboot header, but one can use GRUB.

`qemu-system-i386 -m 32 -serial stdio -kernel k -initrd app -vga std`
is the same as booting into GRUB and `multiboot kernel` and `module app`.

Hacked kernel to add VBE multiboot header. Managed to get graphics going with a modified sel4test-driver app in seL4test. Thus a first milestone achieved! 
In kernel/src/arch/ia32/head.S, replaced

```
#define MULTIBOOT_HEADER_FLAGS
```
with
``` 
#define MULTIBOOT_GRAPHICS 1<<2
#define MULTIBOOT_HEADER_FLAGS (3|MULTIBOOT_GRAPHICS) 
```
and added the following at the end of the multboot header
```
    .long   0                       # header_addr   if flags[16] is set
    .long   0                       # load_addr     if flags[16] is set
    .long   0                       # load_end_addr         if flags[16] is set
    .long   0                       # bss_end_addr  if flags[16] is set
    .long   0                       # entry_addr    if flags[16] is set
    .long   0                       # mode_type     if flags[2] is set 0.. graphics, 1..text
    .long   320                     # width         if flags[2] is set
    .long   200                     # height        if flags[2] is set
    .long   8                       # depth         if flags[2] is set
```
Later today, I discovered that graphics has apparently been added to the experimental branch of the kernel, so I wasted two days of work. Aargh! Oh well, I learned a lot.
Also spent some time trying to understand the build system.

## Wed, W1, June 23, 2015
Started to read up on graphics. Main question: (1) how to switch to graphics mode and (2) how to access video RAM. 

(1) Main problem is that the classic BIOS int 10h interrupt is not available once in protected mode. Experimented with a mini, L4 test kernel from LLP class - main idea is to use GRUB and multiboot specification to set graphics mode. In the multiboot header one can ask GRUB to set a graphics mode and to provide info about VBE data. Managed to boot into kernel with graphic mode set to 320x200 pixels and 8 colors. Writing to video RAM at 0xA0000 worked. Starting QEMU with "-vga std" seems to work better.

Still not clear at this point how I can do this in seL4.

(2) seL4 does explicitly add a capability for 0xB8000 (text mode) but not for 0xA0000. It seems that can be changed in kernel/src/plat/pc99/machine/hardware.c

replace
```
    insert_dev_p_reg( (p_region_t) {
        BIOS_PADDR_VIDEO_RAM_TEXT_MODE_START, BIOS_PADDR_VIDEO_RAM_TEXT_MODE_START + 0x1000
    } );
```
with
```
    insert_dev_p_reg( (p_region_t) {
        BIOS_PADDR_VIDEO_RAM_START, BIOS_PADDR_IVDEO_RAM_END
    } );
```
## Tue, June 23, 2015
Created a "Hello World" app that directly writes to VRAM text. I modified the main.c in the sel4test driver app. The steps are: retype some untyped memory to create a page table, map the page table to the page directory, map video RAM 0xB8000.

## Mon, June 22, 2015
Summer term started today. Read the sel4 reference manual.

## June 18, 2015
Downloaded seL4refOS. It did not compile out-of-the-box, and it took me a while to make it work.

## June 17, 2015
Downloaded seL4test; perused sel4's github repos and main web site; reactivated my old github login and setup.
