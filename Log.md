## Thu, Aug 13, 2015
Finalized project pages and readme files. Project deadline is tomorrow 5pm.
I guess that's it. I call it done, done! It's been an awesome summer term.
So long, and thanks for all the fish.

## Wed, Aug 12, 2015
Project presentation went well! Worked on "keyboard3" in sel4Examples.

## Tue, Aug 11, 2015
Prepared project presentation.

## Tue, Aug 4, 2015 - Mon, Aug 10, 2015
Revisited VBE programming. Created a program for setting the processor from protected mode back to real mode. Learned about keyboard (controller) programming.

## Mon, Aug 3, 2015
Back on working on Tron. Added start screen and general game logic.

## Sat, July 25, 2015 - Sun, Aug. 2, 2015
Spent all week working on project seL4Doom. Lots of fun; lots of good code.

## Fr, July 24, 2015
Improved keyboard handling (demultiplex input) and graphics (draw lines instead of blocks). Added a simulation mode.

## Thu, July 23, 2015
Tuned and added new evaluation functions for game AI.

## Wed, July 22, 2015
Added new evaluation functions for game AI.

## Tue, July 21, 2015
Added a simple, rule based classifier system. (No learning component.)

## Mon, July 20, 2015
Reviewed my old, undergrad AI book for suitable algorithms. Read about classifier systems. Prepared codebase for single player game.

## Sun, July 19, 2015
Imported the cpio code from my "loaddata" test program to Tron. Added a load PPM image function.

## Sat, July 18, 2015
Added a first, basic 2 players game play logic. I never thought about game AI, as it has nothing to do with seL4, but reading about it [here](http://tron.aichallenge.org/index.php) piqued my interest...
 
## Fr, July 17, 2015
Imported some of the IRQ and keyboard code into the Tron codebase. Worked on basic game init code. 

## Thu, July 16, 2015
Created test program "multiirq." The program waits for more than one IRQ (keyboard, COM1, and COM2).
There is one endpoint, and badges are used to identify the input source.
Added TSC based timer to "timer" test program.

## Wed, July 15, 2015
Imported a cleaned-up version of "graphics2." Also, my PR about the libcpio issue has been accepted -  woot!

## Tue, July 14, 2015
Created the build environment (manifest file, project files) in the repo here. Moved all test programs from the forked sel4test repo to a new repo (seL4Examples). 
 
## Mon, July 13, 2015
Created "graphics2." The test program uses seL4_IA32_GetBootInfo() to get info about graphics mode and maps the video RAM with the help of the platsupport library. The program is a nice step forward.
    
## Sun, July 12, 2015
Submitted a PR for the libcpio issue. Looked into Vesa/VBE programming in protected mode. Neither QEMU nor Virtualbox seem to support the VBE3.0 protected mode interface ("PMID" signature). And QEMU does not report the VBE protected mode info via multiboot spec correctly. (It gives me the same value for vbe_mode and vbe_interface_seg.) Virtualbox does report the VBE protected mode interface correctly and I'm able to read the interface table in memory, but the interface only provides access to functions 5, 7, and 9, which is not very exciting. 

## Sat, July 11, 2015
Continued to study VSpaces. Created "ega2" - the test program uses the platsupport library to map the video RAM. 

## Fr, July 10, 2015
Played with endpoints. Created mini test program "badges." Reviewed library code that deals with VSpaces.

## Thu, July 9, 2015
Reviewed libsimple and libsel4vka libraries. Added "threads" test program.


## Wed, July 8, 2015
Reviewed the timer (PIT) code in libplatsupport and the test-driver app. Created test app "timer". 


## Tue, July 7, 2015
Reviewed libcpio. Worked on an example program "loaddata." It took me some time to get it to work correctly, as there might be a bug in libcpio. A first workaround was to replace in file_to_obj.sh
```
echo "SECTIONS { ._archive_cpio : { ${SYMBOL} = . ; *(.*) ; ${SYMBOL}_end = . ; } }" \
        > ${LINK_SCRIPT}
```
with
```
echo "SECTIONS { ._archive_cpio : ALIGN(0x4) { ${SYMBOL} = . ; *(.*) ; ${SYMBOL}_end = . ; } }" \
        > ${LINK_SCRIPT}
```
Then worked on a real fix in the libcpio code and filed an official github "issue."
My current fix is to replace in function cpio_parse_header() in libcpio/src/cpio.c
```
    *data = (void *)align_up(((unsigned long)archive)
            + sizeof(struct cpio_header) + filename_length, CPIO_ALIGNMENT);

    *next = (struct cpio_header *)align_up(((unsigned long)*data) + filesize, CPIO_ALIGNMENT);
```
with
```
     unsigned long data_offset = align_up(sizeof(struct cpio_header) +
            filename_length, CPIO_ALIGNMENT);
    *data = (void *) archive + data_offset;
    *next = (void *) archive + align_up(data_offset + filesize, CPIO_ALIGNMENT);
```

Created a second example program "loaddata2" where I tested the LIB_SEL4_MUSLC_SYS_CPIO_FS option.
This implements a basic read only POSIX mini filesystem ontop a cpio archive. Seems to work fine.

## Mon, July 6, 2015
Installed QEMU and all required packages on the Linuxlab machines. (Installing software without having root access is always fun.) Started to review libcpio.

## Sun, July 5, 2015
Imported the VRAM code I worked on two weeks ago: created "ega" and "graphics" apps.
The latter can now map more than one page.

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

## Wed, June 23, 2015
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
