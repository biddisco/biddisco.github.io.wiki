# Daint

## prerequisites
```
module unload PrgEnv-cray
module load PrgEnv-gnu
#
module unload gcc
module load gcc/6.2.0
#
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC
#
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -march=native -mtune=native -ffast-math -std=c++14"
export LDFLAGS="-dynamic"
export LDCXXFLAGS="$LDFLAGS -std=c++14"

# Apex output
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

# Versions
INSTALL_ROOT=/apps/daint/UES/6.0.UP04/HPX
HWLOC_VER=1.11.7
JEMALLOC_VER=5.0.1
OTF2_VER=2.0
BOOST_VER=1.65.0
BOOST_SUFFIX=1_65_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1
```

### #Boost
```
cdb
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=versioned threading=multi link=shared variant=debug,release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```

### #libfabric
```
./configure --prefix=$INSTALL_ROOT/libfabric --disable-verbs --disable-sockets --disable-usnic --disable-udp --disable-rxm --disable-rxd
```
### #hwloc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER
make -j8 install
```

### #jemalloc
```
cdb
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh
./configure --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```

### OTF2 (for APEX)
```
cdb
wget http://www.vi-hps.org/upload/packages/otf2/otf2-2.0.tar.gz
tar -xzf otf2-2.0.tar.gz
cd otf2-2.0/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```
### PAPI 
```
cdb
wget http://icl.utk.edu/projects/papi/downloads/papi-${PAPI_VER}.tar.gz
tar -xzf papi-${PAPI_VER}.tar.gz
cd papi-${PAPI_VER}/src
./configure --prefix=$INSTALL_ROOT/papi/$PAPI_VER --enable-shared
make -j8 install
```

### HPX : disable logging, perf counters, parcelport, timer/IO pools. (Libfabric OFF)
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/rmaster \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS" \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_PROVIDER=gni \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=ON \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DHPX_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_IO_COUNTERS:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_ACTION_COUNTERS=OFF \
 -DHPX_WITH_PARCEL_PROFILING:BOOL=OFF \
 -DHPX_WITH_STACKTRACES:BOOL=OFF \
 -DHPX_WITH_THREAD_CUMULATIVE_COUNTS:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_THREAD_MANAGER_IDLE_BACKOFF:BOOL=OFF \
 -DHPX_WITH_THREAD_STEALING_COUNTS:BOOL=OFF \
 -DHPX_WITH_VERIFY_LOCKS:BOOL=OFF \
 -DHPX_WITH_TIMER_POOL:BOOL=OFF \
 -DHPX_WITH_IO_POOL:BOOL=OFF \
 -DHPX_WITH_NETWORKING:BOOL=OFF \
 -DHPX_WITH_ZERO_COPY_SERIALIZATION_THRESHOLD=4096 \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 /project/csvis/biddisco/src/hpx
```
### HPX tutorial Release
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/rmaster \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS" \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_PROVIDER=gni \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=OFF \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DHPX_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_IO_COUNTERS:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_ACTION_COUNTERS=OFF \
 -DHPX_WITH_PARCEL_PROFILING:BOOL=OFF \
 -DHPX_WITH_STACKTRACES:BOOL=OFF \
 -DHPX_WITH_THREAD_CUMULATIVE_COUNTS:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_THREAD_MANAGER_IDLE_BACKOFF:BOOL=OFF \
 -DHPX_WITH_THREAD_STEALING_COUNTS:BOOL=OFF \
 -DHPX_WITH_VERIFY_LOCKS:BOOL=OFF \
 -DHPX_WITH_ZERO_COPY_SERIALIZATION_THRESHOLD=4096 \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 /project/csvis/biddisco/src/hpx
```
```
-DSUBPROJECT_Blaze:BOOL=OFF \
-DSUBPROJECT_HPX:BOOL=ON \
-DSUBPROJECT_HPX_linalg:BOOL=ON \
-DSUBPROJECT_HPX_sort:BOOL=OFF \
-DSUBPROJECT_VTKm:BOOL=OFF \
-DSUBPROJECT_Vc:BOOL=OFF \
-DSUBPROJECT_cell_algorithms:BOOL=OFF \
-DSUBPROJECT_cpptest:BOOL=ON \
-DSUBPROJECT_hpxsplat:BOOL=OFF \
-DSUBPROJECT_octotiger:BOOL=OFF \
-DSUBPROJECT_spin_glass_solver:BOOL=OFF \
-DSUBPROJECT_vtkmtest:BOOL=OFF \
-DLAPACK_LIBS:PATH="-L/lib/intel64 -Wl,--no-as-needed -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl" \
-DHDF5_DIR=$INSTALL_ROOT/hdf5/1.8.17/share/cmake \
```
```
make -j8 osu_latency_exe network_storage_exe hello_world_exe
make -j8 tests.unit tests.regressions examples install
```

### Boost 1.63 with Python3 (not tested)
```
echo "using python : 3.4 : /usr/bin/python3 : /usr/include/python3.4 : /usr/lib/python3.4 ;">user-config.jam
./bootstrap.sh --with-python=/usr/bin/python3 --with-python-version=3.4 --with-python-root=/usr/lib/python3.4
./b2 cxxflags="-std=c++11" --prefix=$PREFIX --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

### HPX Release - GCC 6.2.0, +APEX +papi
```
module load boost/1.62.0
module load papi
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=/apps/daint/UES/hpx/0.9.99/gnu_620/rel \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHWLOC_ROOT=/apps/daint/UES/hwloc/1.11.5/gnu_620 \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_ROOT=/apps/daint/UES/jemalloc/4.4.0/gnu_620/ \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=ON \
 -DHPX_WITH_PAPI:BOOL=ON \
 -DHPX_WITH_APEX:BOOL=ON \
 -DAPEX_WITH_OTF2:BOOL=ON \
 -DOTF2_ROOT=/apps/daint/UES/otf2/2.0/gnu_620 \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
 /apps/daint/UES/hpx/src/hpx

make -j8 tests.unit tests.regressions examples install
```

# Older stuff

### HPX Debug
```
module load boost
cmake \
 -DCMAKE_TOOLCHAIN_FILE=/apps/daint/UES/hpx/0.9.99/Cray.cmake \
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_INSTALL_PREFIX=/apps/daint/UES/hpx/0.9.99/gnu_620/devel \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_INCLUDE_DIR:PATH=/apps/daint/UES/jemalloc/4.4.0/include \
 -DJEMALLOC_LIBRARY:FILEPATH=/apps/daint/UES/jemalloc/4.4.0/lib/libjemalloc.so \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
 -DHWLOC_ROOT=/apps/daint/UES/hwloc/1.11.5 \
 /apps/daint/UES/hpx/src/hpx

make -j8 tests.unit tests.regressions examples install
```
```
 -DBOOST_ROOT=/apps/daint/UES/boost/1.56.0/gnu_482 \
 -DBoost_INCLUDE_DIR=/apps/daint/UES/boost/1.56.0/gnu_482/include \
 -DBoost_LIBRARY_DIR=/apps/daint/UES/boost/1.56.0/gnu_482/lib \
```
### CPPtest
```
cmake \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_BUILD_TYPE=Release \
 -DBOOST_ROOT=$BOOST_ROOT \
  ../../src/cpptest/
```
### Hlinalg
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DHDF5_DIR=/scratch/daint/biddisco/apps/hdf5-1.8.17/share/cmake \
 ../../src/hlinalg/
```
### LGD
```
cmake \
    -DHPX_WITH_MALLOC=jemalloc \
    -DCMAKE_BUILD_TYPE=Reease \
    -DCMAKE_PREFIX_PATH=/scratch/daint/biddisco/build/hpx \
    -DBOOST_ROOT=/apps/daint/boost/1.56.0/gnu_482 \
    -DBoost_INCLUDE_DIR=/apps/daint/boost/1.56.0/gnu_482/include \
    -DBoost_LIBRARY_DIR=/apps/daint/boost/1.56.0/gnu_482/lib \
    -DWITH_TYPEMAPS=false \
    -DWITH_BOOST_SERIALIZATION=false \
    -DWITH_QT=false \
    /scratch/daint/biddisco/src/libgeodecomp
```

### hdf5-1.8.17
```
cdb
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8.17/src/hdf5-1.8.17.tar.gz
tar -xzf hdf5-1.8.17.tar.gz
cd hdf5-1.8.17
mkdir build
cd build
cmake \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_PREFIX/hdf5/1.8.17 \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DALLOW_UNSUPPORTED=ON cmake \
 -DHDF5_ENABLE_PARALLEL:BOOL=ON \
 -DHDF5_BUILD_CPP_LIB:BOOL=ON \
 .. 
```
### ParaView
Generate list of plugin setting from cmake cache file
```
grep "PARAVIEW_BUILD_PLUGIN[^-]*:" CMakeCache.txt | sed 's/^/ -D/g' | sed 's/$/ \\/g' | sed 's/TRUE/FALSE/g' | sed 's/FALSE/OFF/g'
```
```
# modules we want 
module load cudatoolkit
module unload PrgEnv-cray
module load PrgEnv-gnu
module swap craype/2.2.0
module swap cray-libsci/13.0.1
module swap cray-mpich/7.0.3
module load cmake
module load viz

# compiler wrapper makes MPI easier, CMake will pick this up
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC

cmake -G Ninja \
 -DCMAKE_MAKE_PROGRAM=/project/csvis/biddisco/src/ninja/ninja \
 -DCMAKE_BUILD_TYPE=Release\
 -DBUILD_SHARED_LIBS:BOOL=TRUE \
 -DPARAVIEW_ENABLE_PYTHON:BOOL=ON \
 -DPARAVIEW_USE_MPI:BOOL=ON \
 -DPARAVIEW_BUILD_QT_GUI:BOOL=OFF \
 -DBUILD_TESTING:BOOL=OFF \
 -DHDF5_DIR=/users/biddisco/apps/daint/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DVTK_USE_SYSTEM_HDF5:BOOL=ON \
 -DOPENGL_INCLUDE_DIR:PATH=/opt/cray/nvidia/default/include \
 -DOPENGL_gl_LIBRARY:FILEPATH=/opt/cray/nvidia/default/lib64/libGL.so \
 -DPARAVIEW_BUILD_PLUGIN_AcceleratedAlgorithms:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_AdiosReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_AnalyzeNIfTIIO:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ArrowGlyph:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_CDIReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_EyeDomeLighting:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ForceTime:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_GMVReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_GeodesicMeasurement:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_H5PartReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_InSituExodus:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_MantaView:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_Moments:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_NonOrthogonalSource:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_PacMan:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_PointSprite:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_RGBZView:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SLACTools:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SciberQuestToolKit:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SierraPlotTools:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_StreamingParticles:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SurfaceLIC:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ThickenLayeredCells:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_UncertaintyRendering:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_VaporPlugin:BOOL=OFF \
 /project/csvis/biddisco/src/paraview

# /scratch/daint/biddisco/src/paraview
```
### BBP-pv
```
cmake \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCUDA_NVCC_FLAGS=-std=c++11 \
 -DCUDA_PROPAGATE_HOST_FLAGS=OFF \
 -DCMAKE_OSX_ARCHITECTURES=x86_64 \
 -DBUILDYARD_DISABLED=ON \
 -DDISABLE_BUILDYARD=ON \
 -DBBP_SDK_JAVA=OFF \
 -DBBP_SDK_PYTHON=OFF \
 -DSUBPROJECT_BBPSDK:BOOL=ON \
 -DSUBPROJECT_BBPTestData:BOOL=OFF \
 -DSUBPROJECT_Brion:BOOL=ON \
 -DSUBPROJECT_Collage:BOOL=OFF \
 -DSUBPROJECT_DSM-Manager:BOOL=ON \
 -DSUBPROJECT_FlatBuffers:BOOL=OFF \
 -DSUBPROJECT_Lunchbox:BOOL=ON \
 -DSUBPROJECT_codash:BOOL=OFF \
 -DSUBPROJECT_dash:BOOL=OFF \
 -DSUBPROJECT_pv_bbp:BOOL=ON \
 -DSUBPROJECT_pv_cuda_piston:BOOL=ON \
 -DSUBPROJECT_pv_meshless:BOOL=ON \
 -DSUBPROJECT_pv_splotch:BOOL=ON \
 -DSUBPROJECT_pv_zoltan:BOOL=ON \
 -DSUBPROJECT_vmmlib:BOOL=ON \
 -DSUBPROJECT_zeq:BOOL=OFF \
 -DPV_CUDA_PISTON_USE_BOOST_TUPLE=OFF \
 -DPV_CUDA_PISTON_BUILD_REPRESENTATION=ON \
 -DPV_MESHLESS_USE_HDF5=ON \
 -DPV_MESHLESS_USE_OPENMP=ON \
 -DPV_SPLOTCH_DISABLE_READERS=ON \
 -DPV_SPLOTCH_USE_CUDA=ON \
 -DPV_SPLOTCH_USE_OPENMP=OFF \
 -DParaView_DIR=/scratch/daint/biddisco/build/pv4 \
 -DH5FDdsm_DIR:PATH=/users/biddisco/apps/daint/h5fddsm/share/cmake/h5fddsm \
 -DHDF5_DIR=/users/biddisco/apps/daint/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DBOOST_ROOT=/apps/daint/boost/1.56.0/gnu_482/ \
 -DBoost_INCLUDE_DIR=/apps/daint/boost/1.56.0/gnu_482/include\
 -DBoost_LIBRARY_DIR=/apps/daint/boost/1.56.0/gnu_482/lib \
 /project/csvis/biddisco/src/bbp-pv
``` 
### EGPGV build
```
cmake -G Ninja -DCMAKE_MAKE_PROGRAM=/project/csvis/biddisco/src/ninja/ninja -DPV_ZOLTAN_USE_ZOLTAN_1:BOOL=ON -DCMAKE_BUILD_TYPE=Debug -DMPIEXEC_MAX_NUMPROCS:STRING=4 -DMPIEXEC_NUMPROC_FLAG:STRING=-n -DMPIEXEC:FILEPATH=aprun -DParaView_DIR:STRING=/project/csvis/biddisco/daint/build/pv5 -DBOOST_ROOT=/apps/daint/boost/1.56.0/gnu_482/ -DBoost_INCLUDE_DIR=/apps/daint/boost/1.56.0/gnu_482/include -DH5FDdsm_DIR:PATH=/users/biddisco/apps/daint/h5fddsm/share/cmake/h5fddsm -DHDF5_DIR=/users/biddisco/apps/daint/hdf5_1_8_cmake/share/cmake/hdf5 -DCMAKE_CXX_FLAGS=-std=c++11 -DBBP_SDK_JAVA=OFF -DBBP_SDK_PYTHON=OFF /project/csvis/biddisco/src/egpgv/
```
