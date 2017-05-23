# Using the intel-cmt-cat package with UEFI Secure Boot enabled.

### Problem Statement:
Some OSV’s (Operating System Vendors) have added support to their distributions for UEFI Secure Boot. 
When running an OS with UEFI Secure Boot enabled on your platform, the following operations are blocked by the OS:
* Inserting kernel modules that are not digitally signed
* MSR (Model Specific Register) writes from user space using the generic MSR kernel module

Intel® Resource Director Technology (RDT) features are programmed by reading and writing CPU MSR’s. 
The intel-cmt-cat software is a user space library and set of utilities for programming Intel® RDT and hence is not compatible with UEFI Secure Boot.
Currently, there are 2 solutions to overcome this issue.

### Solution 1: Library OS interface
If using Linux with kernel 4.10 or above, the library can be initialized to use kernel frameworks (perf and resctrl) to do resource monitoring and allocation.
These frameworks are compatible with UEFI Secure Boot as they are running in kernel space and are part of the OS distribution.
To use the library OS interface, please refer to the [Usage Examples](https://github.com/01org/intel-cmt-cat/wiki/Usage-Examples) wiki page.

### Solution 2: Manual MSR Kernel Module Patch (Linux Example)
For older kernels, it is possible to enable MSR writes from user space when UEFI Secure Boot is enabled.
This can be done by manually editing the generic MSR kernel module, signing it with a MOK (Machine Owner’s Key) and inserting the module.

**To do this, follow these steps:** (Tested on Ubuntu 14.04.5)
1. Download the kernel source code for your kernel to your current directory  
```
# apt-get install dpkg-dev
# apt-get source linux-image-$(uname -r)
```
2. Create a separate directory to copy and build the MSR module  
```
# mkdir -p ~/kernel/msr/
# cp ./linux-X.X.X/arch/x86/kernel/msr.c ~/kernel/msr/
``` 
3. Manually edit the MSR module source code to remove “secure_modules()” conditions that cause it to return an error  
``` diff
108,109c108,109
< 	if (secure_modules())
< 		return -EPERM;
---
> 	/* if (secure_modules()) */
> 	/* 	return -EPERM; */
158,161c158,161
< 		if (secure_modules()) {
< 			err = -EPERM;
< 			break;
< 		}
---
> 		/* if (secure_modules()) { */
> 		/* 	err = -EPERM; */
> 		/* 	break; */
> 		/* } */
```
4. Build the MSR kernel module   
_For information on building the kernel module see:_ http://www.tldp.org/LDP/lkmpg/2.6/html/x181.html     
5. Sign the out-of-tree driver with the MOK key   
_For information on how to sign the driver see:_ https://01.org/linuxgraphics/gfx-docs/drm/admin-guide/module-signing.html   
Example:   
``` 
# /usr/src/linux-headers-X.X.X-X-generic/scripts/sign-file sha256 ../../MOK/MOK_private_key.priv ../../MOK/MOK_public_key.der msr.ko
```
6. Insert the signed out-of-tree module   
``` # insmod ./msr.ko ```

**Note:** For kernels/distros (e.g. RHEL7.x) that have the generic MSR kernel module statically built into the kernel, a kernel rebuild is required after the modifications to the MSR module.

The intel-cmt-cat library and tools should now work as expected with UEFI Secure Boot enabled on the platform.
