### Setup args
```
HPX_ARGS='--hpx:agas=greina14:7910 --hpx:localities=2 -Ihpx.parcel.tcp.enable=1 -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --hpx:threads=1'
```

### Launch using mpiexec
```
mpiexec -hostlist greina14,greina15 -n 1 bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 : -n 1 bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```

### greina14
```
bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 

```
### greina15
```
bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```
### Infiniband checks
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
