Welcome to the fstl wiki!


Shingled Magnetic Recording (SMR) drives offer higher data density and lower cost than Conventional Magnetic Recording (CMR) drives, but with a limitation: they only accept sequential writes. To handle random writes, SMR drives rely on a Shingled Translation Layer (STL) that converts random writes into SMR-acceptable sequential writes. In Device-Managed SMR drives, the STL resides in the drive's firmware, whereas, in Host-Managed SMR drives the STL resides in the host operating system. 

We use this device mapper as a translation layer that manages the SMR write restrictions. The 90th percentile tail latency of our host-based log structured STL is at least 3 - 7times better than that of the device-based STL, and the 99th percentile is at least 50 times better. 
Using our host-based STL, we achieve a **40% performance improvement** over **CMR** drives in ZFS Resilvering workload.

We have written another STL that reverse engineers the STL on the SMR drives. The code for that can be found at
github/csurbhi/hybrid-stl
