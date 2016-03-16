# bbpviz1
### Boost
```
./bootstrap.sh --with-python=python3.4 --prefix=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost-1_59_0
```
```
./b2 cxxflags="-std=c++11" --prefix=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost-1_59_0 --layout=versioned threading=multi link=shared variant=debug,release address-model=64 -j16 --with-python include=/gpfs/bbp.cscs.ch/apps/viz/bbp/dev/python/3.4.3/include/python3.4m install
```
### ParaView
Disable all plugins
```
grep "PARAVIEW_BUILD_PLUGIN[^-]*:" CMakeCache.txt \
  | sed 's/^/ -D/g' \
  | sed 's/$/ \\/g' \
  | sed 's/TRUE/FALSE/g'
```
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DBUILD_TESTING=OFF \
 -DPARAVIEW_QT_VERSION:STRING=5 \
 -DPARAVIEW_USE_MPI=ON \
 -DHDF5_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DVTK_USE_SYSTEM_HDF5:BOOL=ON \
 -DPARAVIEW_BUILD_PLUGIN_AdiosReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_AnalyzeNIfTIIO:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_ArrowGlyph:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_EyeDomeLighting:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_ForceTime:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_GMVReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_GeodesicMeasurement:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_H5PartReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_InSituExodus:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_MantaView:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_MobileRemoteControl:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_Moments:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_NonOrthogonalSource:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_PacMan:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_RGBZView:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SLACTools:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SciberQuestToolKit:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SierraPlotTools:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_StreamingParticles:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SurfaceLIC:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_UncertaintyRendering:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_VRPlugin:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_VaporPlugin:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_PointSprite:BOOL=TRUE \
 ~/src/paraview/
```
### ParaView 5-bbp
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DBUILD_TESTING=OFF \
 -DPARAVIEW_QT_VERSION:STRING=5 \
 -DPARAVIEW_USE_MPI=ON \
 -DHDF5_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DVTK_USE_SYSTEM_HDF5:BOOL=ON \
 -DPARAVIEW_ENABLE_PYTHON:BOOL=ON \
 -DPARAVIEW_BUILD_PLUGIN_AcceleratedAlgorithms:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_AdiosReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_AnalyzeNIfTIIO:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_ArrowGlyph:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_CDIReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_EyeDomeLighting:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_ForceTime:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_GMVReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_GeodesicMeasurement:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_H5PartReader:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_InSituExodus:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_MantaView:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_MobileRemoteControl:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_Moments:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_NonOrthogonalSource:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_PacMan:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_PointSprite:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_RGBZView:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SLACTools:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SciberQuestToolKit:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SierraPlotTools:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_StreamingParticles:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_SurfaceLIC:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_ThickenLayeredCells:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_UncertaintyRendering:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_VRPlugin:BOOL=FALSE \
 -DPARAVIEW_BUILD_PLUGIN_VaporPlugin:BOOL=FALSE \
 ~/src/paraview/

 cmake -DHDF5_DIR=/gpfs/bbp.cscs.ch/apps/viz/bbp/dev/hdf5/1.8.15 -DHDF5_hdf5_LIBRARY_RELEASE:FILEPATH=/gpfs/bbp.cscs.ch/apps/viz/bbp/dev/hdf5/1.8.15/lib/libhdf5.so -DHDF5_hdf5_hl_LIBRARY_RELEASE:FILEPATH=/gpfs/bbp.cscs.ch/apps/viz/bbp/dev/hdf5/1.8.15/lib/libhdf5_hl.so .

```
### Madrid demo
```
cmake \
 -DParaView_DIR=/gpfs/bbp.cscs.ch/project/proj11/biddisco/viz/build/pv4/ \
 -DCMAKE_BUILD_TYPE=Release \
 -DBUILD_TESTING=OFF \
 -DHDF5_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DCMAKE_CXX_FLAGS="-std=c++11 -fPIC" \
 -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF \
 -DCUDA_SEPARABLE_COMPILATION:BOOL=OFF \
 -DPV_SPLOTCH_USE_CUDA:BOOL=ON \
 -DBOOST_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost-1_59_0 \
 -DBoost_INCLUDE_DIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/viz/boost-1_59_0/lib/ \
 ~/src/madrid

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