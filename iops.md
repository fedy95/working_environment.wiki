- [smart](https://ru.wikipedia.org/wiki/S.M.A.R.T.)

### disks
- [ssd 850 evo](https://www.samsung.com/ru/memory-storage/850-evo-sata-3-2-5-inch-ssd/MZ-75E500BW/)

```
fedy95@vm-kde:~/Work$ sudo smartctl -a /dev/sda
smartctl 6.6 2016-05-31 r4324 [x86_64-linux-4.18.0-20-generic] (local build)
Copyright (C) 2002-16, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Vendor:               VMware,
Product:              VMware Virtual S
Revision:             1.0
User Capacity:        85 899 345 920 bytes [85,8 GB]
Logical block size:   512 bytes
Rotation Rate:        Solid State Device
Device type:          disk
Local Time is:        Tue Oct 15 20:51:45 2019 MSK
SMART support is:     Unavailable - device lacks SMART capability.

=== START OF READ SMART DATA SECTION ===
Current Drive Temperature:     0 C
Drive Trip Temperature:        0 C

Error Counter logging not supported

Device does not support Self Test logging
```

```
fedy95@vm-kde:~/Work$ iostat
Linux 4.18.0-20-generic (vm-kde)        15.10.2019      _x86_64_        (8 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           0,50    0,00    0,56    0,01    0,00   98,93

Device             tps    kB_read/s    kB_wrtn/s    kB_read    kB_wrtn
loop0             0,00         0,01         0,00       1165          0
loop1             0,00         0,01         0,00       1137          0
loop2             0,00         0,01         0,00       1145          0
loop3             0,00         0,01         0,00       1121          0
loop4             0,00         0,01         0,00       1220          0
loop5             0,10         0,11         0,00      10899          0
loop6             0,12         0,13         0,00      12277          0
loop7             0,00         0,00         0,00          8          0
scd0              0,01         0,61         0,00      59560          0
sda               5,15        21,11       179,79    2056201   17514944
```

```
fedy95@vm-kde:~/Downloads$ fio --randrepeat=1 --ioengine=libaio --direct=1 --gtod_reduce=1 --name=fiotest --filename=fiotest --bs=4k --iodepth=64 --size=4G --readwrite=randrw --rwmixread=75
fiotest: (g=0): rw=randrw, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
fio-3.1
Starting 1 process
fiotest: Laying out IO file (1 file / 4096MiB)
Jobs: 1 (f=1): [m(1)][100.0%][r=53.5MiB/s,w=17.6MiB/s][r=13.7k,w=4506 IOPS][eta 00m:00s]
fiotest: (groupid=0, jobs=1): err= 0: pid=119927: Tue Oct 15 21:34:52 2019
   read: IOPS=13.0k, BW=50.9MiB/s (53.4MB/s)(3070MiB/60281msec)
   bw (  KiB/s): min=47000, max=56728, per=99.87%, avg=52081.67, stdev=1648.62, samples=120
   iops        : min=11750, max=14182, avg=13020.32, stdev=412.16, samples=120
  write: IOPS=4357, BW=17.0MiB/s (17.8MB/s)(1026MiB/60281msec)
   bw (  KiB/s): min=15576, max=18728, per=99.87%, avg=17405.26, stdev=617.25, samples=120
   iops        : min= 3894, max= 4682, avg=4351.21, stdev=154.33, samples=120
  cpu          : usr=0.21%, sys=95.93%, ctx=472436, majf=0, minf=7
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=785920,262656,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=50.9MiB/s (53.4MB/s), 50.9MiB/s-50.9MiB/s (53.4MB/s-53.4MB/s), io=3070MiB (3219MB), run=60281-60281msec
  WRITE: bw=17.0MiB/s (17.8MB/s), 17.0MiB/s-17.0MiB/s (17.8MB/s-17.8MB/s), io=1026MiB (1076MB), run=60281-60281msec

Disk stats (read/write):
  sda: ios=784589/262270, merge=2/45, ticks=1024/4608, in_queue=103140, util=98.95%
```