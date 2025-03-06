Welcome to the fstl wiki!

Shingled Magnetic Recording (SMR) drives offer higher data density and lower cost than Conventional Magnetic Recording (CMR) drives, but with a limitation: they only accept sequential writes. To handle random writes, SMR drives rely on a Shingled Translation Layer (STL) that converts random writes into SMR-acceptable sequential writes. In Device-Managed SMR drives, the STL resides in the drive's firmware, whereas, in Host-Managed SMR drives the STL resides in the host operating system. 

We use this device mapper as a translation layer that manages the SMR write restrictions. The 90th percentile tail latency of our host-based log structured STL is at least 3 - 7times better than that of the device-based STL, and the 99th percentile is at least 50 times better. 
Using our host-based STL, we achieve a **40% performance improvement** over **CMR** drives in ZFS Resilvering workload.

To test this, follow these steps:
1. ```./format <device name>```
2. Copy the last line of the output from the above step. It will look something like: ```/sbin/dmsetup create TL1 --table ....```

This will create a block device that is exported without any write restrictions.
Now you can format your filesystem of choice and start using this. Alternatively you can run fio tests on top of this.


We have written another STL that reverse engineers the STL on the SMR drives. The code for that can be found at
[csurbhi/hybrid-stl ](https://github.com/csurbhi/hybrid-stl.git)