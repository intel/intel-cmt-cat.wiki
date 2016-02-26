###Welcome to the intel-cmt-cat wiki!###

This software package provides basic support for Platform QoS (PQoS) technologies: 
Cache Monitoring Technology (CMT), Memory Bandwidth Monitoring (MBM)
and Cache Allocation Technology (CAT).

CMT, MBM and CAT provide the hardware framework to monitor and manage shared CPU resources, like last level cache (LLC) and memory bandwidth. The increased number of workloads running simultaneously in the system the higher pressure on shared CPU resources and the lower performance determinism. These technologies allow give tools to manage shared resources in order to isolate workloads and improve determinism.

Linux is the only supported operating system at the moment. The software package leverages recent Linux perf system call extensions for CMT and MBM. However, it can operate without these extensions being available. The only dependencies of the software is access to 'msr' kernel module, C and pthreads libraries.

For more information, visit our other wiki pages:
* [Usage Examples](https://github.com/01org/intel-cmt-cat/wiki/Usage-Examples)
* [FAQ](https://github.com/01org/intel-cmt-cat/wiki/FAQ)
* [Useful Links](https://github.com/01org/intel-cmt-cat/wiki/Useful-links)