## July 2021 : libfabric over sockets laptop
### node 0 
\# use --hpx:node=0 or --hpx:console
```
bin/network_storage  \
  --hpx:node=0 --hpx:localities=2 \
  -Ihpx.parcel.bootstrap=libfabric -Ihpx.parcel.libfabric.enable=1 -Ihpx.parcel.mpi.enable=0 -Ihpx.parcel.message_handlers=0 \
  --hpx:threads=1 --localMB=2 --transferKB=1024  
```
### node 1..N
\# use --hpx:worker and hpx:agas=address of node 0
```
bin/network_storage \
  --hpx:agas=127.0.0.1:7910 --hpx:worker --hpx:localities=2 \
  -Ihpx.parcel.bootstrap=libfabric -Ihpx.parcel.libfabric.enable=1 -Ihpx.parcel.mpi.enable=0 -Ihpx.parcel.message_handlers=0 \
  --hpx:threads=1 --localMB=2 --transferKB=1024
```

### Laptop (8.pus on 4.cores): libfabric SOCKETS testing (libfabric parcelport boot)
\# 4 localities using 2 threads each - bind threads to separate cores
```
# test print out command-line
for l in {0..3}; do echo "$l : " bin/network_storage --hpx:localities=4 --hpx:node=$l \
--hpx:threads=2 --hpx:bind=thread:0-1=numanode:0.core:$l.pu:0-1 --hpx:print-bind \
--localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 ; done

# run 8 jobs on 8 pus (2 pus per core)
for l in {0..3}; do bin/network_storage --hpx:localities=4 --hpx:node=$l \
--hpx:threads=2 --hpx:bind=thread:0-1=numanode:0.core:$l.pu:0-1 --hpx:print-bind \
--localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 & done
```
\# 8 localities using 1 thread each - bind threads to separate pus
```
# test print out command-line
for l in {0..7}; do echo "$l : " bin/network_storage --hpx:localities=8 --hpx:node=$l \
--hpx:threads=1 --hpx:bind=thread:0=numanode:0.core:$(($l/2)).pu:$(($l%2)) --hpx:print-bind \
--localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 ; done

# run 8 jobs on 8 pus (2 pus per core)
for l in {0..7}; do bin/network_storage --hpx:localities=8 --hpx:node=$l \
--hpx:threads=1 --hpx:bind=thread:0=numanode:0.core:$(($l/2)).pu:$(($l%2)) --hpx:print-bind \
--localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 & done
```

### Laptop (8.pus on 4.cores): libfabric SOCKETS testing (libfabric parcelport boot)
\# 2 localities using 4 threads each - node 0 on cores 0-1, node 1 on cores 2-3
```
# node 0
bin/network_storage --hpx:threads=4 --hpx:bind=thread:0-3=numanode:0.core:0-1.pu:0-1 --hpx:print-bind --localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 --hpx:localities=2 --hpx:node=0
# node 1
bin/network_storage --hpx:threads=4 --hpx:bind=thread:0-3=numanode:0.core:2-3.pu:0-1 --hpx:print-bind --localMB=64 --transferKB=1 --iterations=128 -Ihpx.parcel.libfabric.enable=1 --hpx:localities=2 --hpx:node=1
```
### Laptop (8.pus on 4.cores): libfabric SOCKETS testing (libfabric parcelport boot)
\# 2 localities using 4 cores each - bind threads on node 0 to pu-0 and node 1 to pu-1 on each core
```
# node 0
bin/network_storage --hpx:threads=4 --hpx:bind=thread:0-3=numanode:0.core:0-3.pu:0 --hpx:print-bind --localMB=16 --transferKB=8 --iterations=128 -Ihpx.parcel.libfabric.enable=1 --hpx:localities=2 --hpx:node=0
# node 1
bin/network_storage --hpx:threads=4 --hpx:bind=thread:0-3=numanode:0.core:0-3.pu:1 --hpx:print-bind --localMB=16 --transferKB=8 --iterations=128 -Ihpx.parcel.libfabric.enable=1 --hpx:localities=2 --hpx:node=1
```

### Laptop: libfabric SOCKETS testing (old, uses tcp parcelport for booting)
\# 4 cores, 8 pus, bind 2 threads per process to separate cores
```
# agas server 
bin/network_storage --iterations=20 --localMB=8 --transferKB=1 --no-local=1 \
  --hpx:agas=localhost:7910 --hpx:hpx=localhost:7910 --hpx:localities=3 \
  -Ihpx.parcel.libfabric.enable=1 -Ihpx.parcel.bootstrap=libfabric \
  --hpx:threads=2 --hpx:high-priority-threads=1 \
  --hpx:bind=thread:0-1=numanode:0.core:2.pu:0-1 --hpx:print-bind

# worker #0
bin/network_storage --iterations=20 --localMB=8 --transferKB=1 --no-local=1 \
  --hpx:agas=localhost:7910 --hpx:hpx=localhost:7911 --hpx:localities=3 --hpx:worker \
  -Ihpx.parcel.libfabric.enable=1 -Ihpx.parcel.bootstrap=libfabric \
  --hpx:threads=2 --hpx:high-priority-threads=1 \
  --hpx:bind=thread:0-1=numanode:0.core:0.pu:0-1 --hpx:print-bind
 
# worker 1
bin/network_storage --iterations=20 --localMB=8 --transferKB=1 --no-local=1 \
  --hpx:agas=localhost:7910 --hpx:hpx=localhost:7912 --hpx:localities=3 --hpx:worker \
  -Ihpx.parcel.libfabric.enable=1 -Ihpx.parcel.bootstrap=libfabric \
  --hpx:threads=2 --hpx:high-priority-threads=1 \
  --hpx:bind=thread:0-1=numanode:0.core:1.pu:0-1 --hpx:print-bind
```

### Greina Infiniband parcelport Setup
```
HPX_ARGS='--hpx:agas=greina14:7910 --hpx:localities=2 -Ihpx.parcel.tcp.enable=1 -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --hpx:threads=1'
```

### Launch using mpiexec
```
mpiexec -hostlist greina14,greina15 -n 1 bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 : -n 1 bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```
### Logging
```
--hpx:debug-hpx-log -Ihpx.logging.format="%idx% %hpxthread% |\n"
```
### greina14
```
bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 

```
### greina15
```
bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```
### Infiniband checks (Unidirectional)
```
greina14:$ ib_write_bw -a -F 
```
```
greina15:$ ib_write_bw -a -F greina14
---------------------------------------------------------------------------------------
                    RDMA_Write BW Test
 Dual-port       : OFF		Device         : mlx5_0
 Number of qps   : 1		Transport type : IB
 Connection type : RC		Using SRQ      : OFF
 TX depth        : 128
 CQ Moderation   : 100
 Mtu             : 4096[B]
 Link type       : IB
 Max inline data : 0[B]
 rdma_cm QPs	 : OFF
 Data ex. method : Ethernet
---------------------------------------------------------------------------------------
 local address: LID 0x24 QPN 0x0142 PSN 0x80559 RKey 0x2a7ead VAddr 0x002aaaad400000
 remote address: LID 0x22 QPN 0x0137 PSN 0x1c16d2 RKey 0x34088f VAddr 0x002aaaad000000
---------------------------------------------------------------------------------------
 #bytes     #iterations    BW peak[MB/sec]    BW average[MB/sec]   MsgRate[Mpps]
 2          5000             9.10               8.84   		   4.635380
 4          5000             33.23              31.54  		   8.267831
 8          5000             66.69              62.90  		   8.243858
 16         5000             132.92             123.95 		   8.122972
 32         5000             265.84             246.84 		   8.088418
 64         5000             531.67             505.13 		   8.276110
 128        5000             1055.98            984.96 		   8.068770
 256        5000             2126.68            1971.81		   8.076546
 512        5000             4209.38            3913.84		   8.015546
 1024       5000             5586.84            5175.28		   5.299487
 2048       5000             5954.67            5755.66		   2.946895
 4096       5000             6224.14            6048.75		   1.548480
 8192       5000             6128.44            6057.32		   0.775337
 16384      5000             6085.53            6084.43		   0.389404
 32768      5000             6125.57            6110.12		   0.195524
 65536      5000             6187.21            6125.66		   0.098011
 131072     5000             6145.36            6137.32		   0.049099
 262144     5000             6125.41            6123.36		   0.024493
 524288     5000             6122.73            6116.03		   0.012232
 1048576    5000             6120.52            6113.24		   0.006113
 2097152    5000             6134.16            6124.14		   0.003062
 4194304    5000             6404.14            6291.05		   0.001573
 8388608    5000             6125.22            6120.92		   0.000765
---------------------------------------------------------------------------------------
```
### Infiniband checks (Bidirectional)
```
greina14:$ ib_write_bw -a -F -b
```
```
---------------------------------------------------------------------------------------
greina15:$ ib_write_bw -a -F -b greina14
---------------------------------------------------------------------------------------
                    RDMA_Write Bidirectional BW Test
 Dual-port       : OFF		Device         : mlx5_0
 Number of qps   : 1		Transport type : IB
 Connection type : RC		Using SRQ      : OFF
 TX depth        : 128
 CQ Moderation   : 100
 Mtu             : 4096[B]
 Link type       : IB
 Max inline data : 0[B]
 rdma_cm QPs	 : OFF
 Data ex. method : Ethernet
---------------------------------------------------------------------------------------
 local address: LID 0x24 QPN 0x011e PSN 0xc52cd2 RKey 0x024293 VAddr 0x002aaaad400000
 remote address: LID 0x22 QPN 0x0113 PSN 0xc4c3a2 RKey 0x2f85c4 VAddr 0x002aaaad000000
---------------------------------------------------------------------------------------
 #bytes     #iterations    BW peak[MB/sec]    BW average[MB/sec]   MsgRate[Mpps]
 2          5000             18.32              18.10  		   9.488249
 4          5000             69.27              65.26  		   17.107370
 8          5000             138.60             131.13 		   17.187655
 16         5000             277.09             264.45 		   17.331226
 32         5000             553.33             517.98 		   16.973018
 64         5000             1112.59            1051.77		   17.232193
 128        5000             2217.09            2084.82		   17.078832
 256        5000             4434.18            4159.79		   17.038510
 512        5000             8234.39            7847.81		   16.072306
 1024       5000             10592.11            10438.24		   10.688754
 2048       5000             11851.66            11829.29		   6.056595
 4096       5000             12269.05            12252.31		   3.136590
 8192       5000             12488.15            12486.40		   1.598260
 16384      5000             12590.74            12589.41		   0.805722
 32768      5000             12650.44            12650.06		   0.404802
 65536      5000             12679.16            12678.96		   0.202863
 131072     5000             12698.25            12698.15		   0.101585
 262144     5000             12704.98            12704.46		   0.050818
 524288     5000             12706.09            12705.95		   0.025412
 1048576    5000             12708.67            12708.65		   0.012709
 2097152    5000             12708.62            12708.51		   0.006354
 4194304    5000             12705.40            12704.73		   0.003176
 8388608    5000             12701.49            12691.63		   0.001586
---------------------------------------------------------------------------------------
```
