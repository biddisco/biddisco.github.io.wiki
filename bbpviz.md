# bbpviz1
### ParaView
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DPARAVIEW_QT_VERSION:STRING=5 \
 -DPARAVIEW_USE_MPI=ON \
 -DHDF5_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DVTK_USE_SYSTEM_HDF5:BOOL=ON \
 ~/src/paraview/
```

### HPX
```
cmake \
-DCMAKE_CXX_FLAGS=-std=c++11 \
-DCMAKE_BUILD_TYPE=Debug \
-DHPX_WITH_GENERIC_CONTEXT_COROUTINES:BOOL=OFF \
-DHPX_WITH_MALLOC=system \
-DHPX_WITH_HWLOC=ON \
-DBOOST_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost_1_56_0 \
-DHWLOC_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/hwloc-1.10.1 \
-DHPX_WITH_PARCELPORT_VERBS:BOOL=ON \
-DHPX_PARCELPORT_VERBS_DEVICE:STRING=mlx4_0 \
-DHPX_PARCELPORT_VERBS_INTERFACE:STRING=ib0 \
-DHPX_PARCELPORT_VERBS_MAX_MEMORY_CHUNKS:STRING=100 \
-DHPX_PARCELPORT_VERBS_MEMORY_CHUNK_SIZE:STRING=4096 \
-DHPX_PARCELPORT_VERBS_MESSAGE_PAYLOAD:STRING=512 \
-DRDMAHELPER_WITH_LOGGING:BOOL=ON \
-DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
-DBoost_DEBUG=ON ~/src/hpx
```
### Testing network_storage
To work around cpubind issues with hwloc, make sure nodes are allocated fully by specifying --cpus-per-task=16 to get all cores on each node exclusively.
```
salloc -N 2 --cpus-per-task=16 --account=proj11 --partition=test --time=04:00:00
srun --tasks-per-node=1 -n 2 bin/network_storage -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --transferKB=16 --localMB=1024 --hpx:threads=16
```
### Testing from nodes individually
```
bin/network_storage -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --transferKB=16 --localMB=1024 --hpx:threads=16 --hpx:localities 2 --hpx:nodes bbpviz008 bbpviz009 --hpx:endnodes --hpx:node 0
bin/network_storage -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --transferKB=16 --localMB=1024 --hpx:threads=16 --hpx:localities 2 --hpx:nodes bbpviz008 bbpviz009 --hpx:endnodes --hpx:node 1
```
```bash
/gpfs/bbp.cscs.ch/home/biddisco/src/python-hostlist/hostlist -e $(squeue -o "%.8u %N" | awk '/biddisco/ {print $2'})
```