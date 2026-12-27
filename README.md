Some scripts for initramfs using busybox for quickly starting the linux kernel in QEMU with networking support inside the VM. For personal use. Tested with busybox 1_37_stable branch.

Derived from resources:
- www.youtube.com/watch?v=eGHQU0EUQWQ
- https://embeddedpathashala.com/busybox-init-and-inittab-explained/

Beforehand, ensure that the linux kernel and busybox repos are cloned in an accessible directory. Ensure WGET and related configs are disabled before building busybox. After doing "make" and "make CONFIG_PREFIX=$PWD/BUSYBOX" in the cloned busybox repo, copy the contents of resulting "BUSYBOX" directory (after removing linuxrc inside it) in the busybox repo into this repository's directory. Then in this repository's directory, make the directories "mnt/root", "dev", "proc", and "sys".

From this repository's directory, use below for creating initramfs file.
```bash
find bin dev etc init mnt proc sbin sys usr | cpio -o -H newc | gzip > path/to/cpio.gz
```

The above command will generate the initramfs to use with QEMU.

Create a .img file for qemu for persistent storage using the below. The last argument can be changed to specify the size of the img file.
```bash
qemu-img create -f raw path/to/img 20G
mkfs.ext4 path/to/img
```

Then, use below for starting QEMU with initramfs cpio file. Note, compiled kernel source is necessary. The bzImage will be located under arch/x86_64/boot/bzImage in the kernel source repo.
```bash 
qemu-system-x86_64 -kernel path/to/bzImage -initrd path/to/cpio.gz -drive file=path/to/img,format=raw -nographic -append "console=ttyS0 nokaslr root=/dev/sda" -enable-kvm -cpu host -m 4G
```

