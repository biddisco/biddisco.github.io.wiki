## prerequisites
```
GCC_version=7.3.0
CMAKE_version=3.14.5
MPI_version=7.7.9

# Versions
INSTALL_ROOT=/apps/daint/UES/biddisco/gcc/$GCC_version

HWLOC_VER=2.0.4
JEMALLOC_VER=5.2.1
OTF2_VER=2.1.1
BOOST_VER=1.68.0
BOOST_SUFFIX=1_68_0
BOOST_ROOT=$INSTALL_ROOT/boost/$GCC_version/$BOOST_VER
PAPI_VER=5.5.1
VC_VER=1.4.1
HDF5_VER=1.8.12
SILO_VER=4.10.2

# Modules
module unload PrgEnv-cray
module load   PrgEnv-gnu
#
module unload gcc
module load   gcc/$GCC_version
module unload cray-libsci
module unload cray-mpich
module load   cray-mpich/$MPI_version
module load   daint-gpu
module load   CMake/$CMAKE_version
module load   cudatoolkit/9.2.148_3.19-6.0.7.1_2.1__g3d9acc8

# Optional MKL, Vampir, Papi, etc
# module load intel
# module load  papi

# Make sure compiler is detected well
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC

# flags we want CMake and configure to pick up
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -march=native -mtune=native -ffast-math -std=c++14"
export LDFLAGS="-ldl"
export LDCXXFLAGS="$LDFLAGS -std=c++14 -latomic"

# Apex output
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

# defaults for JB
export SRC=/apps/daint/UES/biddisco/src
export BLD=/apps/daint/UES/biddisco/build

# Aliases
alias cds='cd $SCRATCH'
alias cdc='cd $SRC'
alias cdb='cd $BLD'
```

### #HPX with Cuda for Octotiger 
```
# note: export HPX_VERSION=65c22662ccd5c63f43421cf76ca29d8222bf7f23
cdb ; mkdir hpocto ; cd hpocto
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx4octotiger-release \
 -DHPX_WITH_CXX14=ON \
 -DCMAKE_CXX_FLAGS="${CXXFLAGS} ${CUDAFLAGS}" \
 -DCMAKE_EXE_LINKER_FLAGS="${LDCXXFLAGS} ${CUDAFLAGS}" \
 -DCMAKE_SHARED_LINKER_FLAGS="${LDCXXFLAGS} ${CUDAFLAGS}" \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DHPX_WITH_CUDA=ON \
 -DHPX_WITH_CUDA_ARCH=sm_60 \
 -DCUDA_HOST_COMPILER=/opt/gcc/6.2.0/bin/gcc \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DHPX_WITH_DATAPAR_VC:BOOL=OFF \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
 -DHPX_WITH_DISABLED_SIGNAL_EXCEPTION_HANDLERS=ON \
 -DHPX_WITH_NETWORKING:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=ON \
 -DHPX_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
 -DHPX_WITH_IO_COUNTERS:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_ACTION_COUNTERS=OFF \
 -DHPX_WITH_PARCEL_PROFILING:BOOL=OFF \
 -DHPX_WITH_STACKTRACES:BOOL=OFF \
 -DHPX_WITH_THREAD_CUMULATIVE_COUNTS:BOOL=OFF \
 -DHPX_WITH_THREAD_STEALING_COUNTS:BOOL=OFF \
 -DHPX_WITH_VERIFY_LOCKS:BOOL=OFF \
 -DHPX_WITH_TIMER_POOL:BOOL=ON \
 -DHPX_WITH_IO_POOL:BOOL=ON \
 -DHPX_WITH_ZERO_COPY_SERIALIZATION_THRESHOLD=4096 \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 $SRC/hpx
```

### #Octotiger
```
# make sure you add `cmake_policy(SET CMP0074 NEW)` to octotiger cmakelists 
# and use HDF5_ROOT in cmake invocation
# for build dir -DHPX_DIR=$BLD/hpx-master-release/lib/cmake/HPX/
# for install dir -DHPX_DIR=$INSTALL_ROOT/hpx4octotiger-release/lib64/cmake/HPX/
cmake \
     -DCMAKE_INSTALL_PREFIX=${INSTALL_ROOT}/octotiger \
     -DCMAKE_CXX_FLAGS="$CXXFLAGS -fpermissive" \
     -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS -lz" \
     -DCMAKE_SHARED_LINKER_FLAGS="$LDCXXFLAGS" \
     -DOCTOTIGER_WITH_CUDA=ON \
     -DCUDA_HOST_COMPILER=/opt/gcc/6.2.0/bin/gcc \
     -DCMAKE_BUILD_TYPE=Release \
     -DBOOST_ROOT=$BOOST_ROOT \
     -DSilo_DIR=$INSTALL_ROOT/silo \
     -DCMAKE_CUDA_FLAGS="-arch=sm_60 -std=c++14" \
     -DHDF5_ROOT=$INSTALL_ROOT/hdf5/$HDF5_VER \
     -DOCTOTIGER_WITH_BLAST_TEST=OFF \
     -DOCTOTIGER_WITH_Vc=ON \
     -DVc_ROOT=${INSTALL_ROOT}/Vc \
     -DHPX_DIR=$INSTALL_ROOT/hpx4octotiger-release/lib64/cmake/HPX/ \
     $SRC/octotiger
```

## #Build settings for HPX/Octotiger Dependencies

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
./configure --disable-verbs --disable-sockets --disable-usnic --disable-udp --disable-rxm --disable-rxd --disable-shm --disable-mrail --disable-tcp --enable-gni --prefix=$INSTALL_ROOT/libfabric --no-recursion
```

### #hwloc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v2.0/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --disable-cuda --disable-opencl --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER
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

### #OTF2 (for APEX)
```
cdb
wget http://www.vi-hps.org/upload/packages/otf2/otf2-$OTF2-VER.tar.gz
tar -xzf otf2-$OTF2_VER.tar.gz
cd otf2-$OTF2_VER/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```

### #PAPI 
```
cdb
wget http://icl.utk.edu/projects/papi/downloads/papi-${PAPI_VER}.tar.gz
tar -xzf papi-${PAPI_VER}.tar.gz
cd papi-${PAPI_VER}/src
./configure --prefix=$INSTALL_ROOT/papi/$PAPI_VER --enable-shared
make -j8 install
```

### #HDF5
```
cdb
wget https://github.com/live-clones/hdf5/archive/hdf5-${HDF5_VER//./_}.tar.gz
tar -xzf hdf5-${HDF5_VER//./_}.tar.gz
cd hdf5-hdf5-${HDF5_VER//./_}
mkdir build
cd build
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS" \
 -DALLOW_UNSUPPORTED=ON \
 -DHDF5_ENABLE_PARALLEL:BOOL=ON \
 -DHDF5_BUILD_CPP_LIB:BOOL=OFF \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hdf5/$HDF5_VER \
 ..
make -j8 install
```

### #Silo (needs older 1.8.12 version of hdf5 due to H5Pset_fapl_mpiposix link error)
```
cdb
wget https://wci.llnl.gov/content/assets/docs/simulation/computer-codes/silo/silo-${SILO_VER}/silo-${SILO_VER}.tar.gz
tar -xf silo-${SILO_VER}.tar.gz 
cd silo-${SILO_VER}/
autoreconf -ifv
./configure --prefix=${INSTALL_ROOT}/silo --with-hdf5=$INSTALL_ROOT/hdf5/$HDF5_VER/include,$INSTALL_ROOT/hdf5/$HDF5_VER/lib/ --enable-optimization
```
### #Vc
```
cmake
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
  -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/Vc \
  ~/src/Vc 
```
