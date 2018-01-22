## Welcome to the intel-cmt-cat wiki!

This software package provides basic support for Intel(R) Resource Director Technology: 
Cache Monitoring Technology (CMT), Memory Bandwidth Monitoring (MBM), Cache Allocation Technology (CAT) and Code and Data Prioritization (CDP).

Intel(R) RDT provides the hardware framework to monitor and manage shared CPU resources, like cache and memory bandwidth. An increase in the number of workloads running simultaneously on a system increases pressure on shared CPU resources resulting in lower performance determinism. Intel(R) RDT technologies can monitor and control the allocation of key shared system resources to help improve determinism.

### OS Support
Linux is the primary supported operating system at the moment. There is a FreeBSD port of the software but due to limited validation scope it is rather experimental at this stage.
The software package leverages the Linux perf system call extensions for CMT and MBM and more recently, the Resctrl interface for CAT, CDP and MBA. The creation of intel-cmt-cat predates Intel(R) RDT enabling in the Linux kernel and it can operate with and without these extensions being available. On modern kernels, it is advised to use the kernel/OS interface. The only dependencies of intel-cmt-cat is access to C and pthreads libraries and:
* without kernel extensions -  'msr'  kernel module
* with kernel extensions - Intel(R) RDT extended Perf system call and Resctrl filesystem

The Linux kernel received support for Intel(R) RDT features and its interfaces should be used when available. Details about these interfaces can be found in [intel_rdt_ui.txt](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/x86/intel_rdt_ui.txt). This software package, intel-cmt-cat, remains to work seamlessly in all Linux kernel versions. 

The Linux kernel versions and Intel(R) RDT features supported by them are:
* CAT support was added v4.10 with kernel configuration option CONFIG_INTEL_RDT_A
* MBA support was added in v4.12, also enabled with same kernel configuration option CONFIG_INTEL_RDT_A
* MBM and CMT support was added in v4.14 and the kernel configuration for allocation and monitoring changed to CONFIG_INTEL_RDT

For more information, visit our other wiki pages:
* [Usage Examples](https://github.com/01org/intel-cmt-cat/wiki/Usage-Examples)
* [FAQ](https://github.com/01org/intel-cmt-cat/wiki/FAQ)
* [Useful Links](https://github.com/01org/intel-cmt-cat/wiki/Useful-links)
* [resctrl](https://github.com/01org/intel-cmt-cat/wiki/resctrl)