# Daint for Octotiger/DCA++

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
FFTW_VER=3.3.8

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
module load   cudatoolkit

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
./configure --disable-verbs --disable-sockets --disable-usnic --disable-udp --disable-rxm --disable-rxd --disable-shm --disable-mrail --disable-tcp --disable-hook_debug --disable-perf --disable-rstream --disable-efa --enable-gni --prefix=$INSTALL_ROOT/libfabric --no-recursion
```

### #hwloc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v2.0/downloads/hwloc-$HWLOC_VER.tar.gz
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

### tcmalloc
```
./configure --prefix=$INSTALL_ROOT/gperftools --enable-minimal
```
\# if error `configure: error: cannot find install-sh, install.sh, or shtool in "." "./.." "./../.."`
```
libtoolize --force
aclocal
autoheader
automake --force-missing --add-missing
autoconf
./configure --prefix=$INSTALL_ROOT/gperftools --enable-minimal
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

### #FFTW3 
```
cdb
wget http://www.fftw.org/${FFTW_VER}.tar.gz
tar -xf fftw-${FFTW_VER}.tar.gz 
fftw-${FFTW_VER}/
./configure --prefix=$INSTALL_ROOT/fftw/3.3.8
make -j8 install
```

### #Vc
```
cdc
git clone --branch=1.4.1 --depth=1 https://github.com/VcDevel/Vc.git
cdb ; mkdir vc ; cd vc
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/Vc \
 $SRC/Vc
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
### #Enabling libfabric
```
cmake \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=ON \
 -DHPX_PARCELPORT_LIBFABRIC_PROVIDER=gni \
 -DHPX_PARCELPORT_LIBFABRIC_64K_PAGES:STRING=20 \
 -DHPX_PARCELPORT_LIBFABRIC_DEBUG_LOCKS:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_ENDPOINT:STRING=rdm \
 -DHPX_PARCELPORT_LIBFABRIC_MAX_PREPOSTS:STRING=512 \
 -DHPX_PARCELPORT_LIBFABRIC_MAX_SENDS:STRING=128 \
 -DHPX_PARCELPORT_LIBFABRIC_MEMORY_CHUNK_SIZE:STRING=4096 \
 -DHPX_PARCELPORT_LIBFABRIC_MEMORY_COPY_THRESHOLD:STRING=4096 \
 -DHPX_PARCELPORT_LIBFABRIC_WITH_BOOTSTRAPPING:BOOL=TRUE \
 -DHPX_PARCELPORT_LIBFABRIC_WITH_DEV_MODE:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_WITH_LOGGING:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_WITH_PERFORMANCE_COUNTERS:BOOL=OFF \

```

### #Octotiger
```
# make sure you add cmake_policy(SET CMP0074 NEW) to octotiger cmakelists 
# and use HDF5_ROOT in cmake invocation
cmake \
     -DCMAKE_PREFIX_PATH=${INSTALL_ROOT}/hpx \
     -DCMAKE_CXX_FLAGS="$CXXFLAGS -fpermissive" \
     -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS -lz" \
     -DCMAKE_SHARED_LINKER_FLAGS="$LDCXXFLAGS" \
     -DOCTOTIGER_WITH_CUDA=ON \
     -DCUDA_HOST_COMPILER=/opt/gcc/6.2.0/bin/gcc \
     -DCMAKE_BUILD_TYPE=Release \
     -DVc_DIR=$INSTALL_ROOT/Vc/lib/cmake/Vc \
     -DBOOST_ROOT=$BOOST_ROOT \
     -DHPX_DIR=$INSTALL_ROOT/hpx4octotiger-release/lib64/cmake/HPX/ \
     -DSilo_DIR=$INSTALL_ROOT/silo \
     -DCMAKE_CUDA_FLAGS="-arch=sm_60 -std=c++14" \
     -DHDF5_ROOT=$INSTALL_ROOT/hdf5/$HDF5_VER \
     -DOCTOTIGER_WITH_BLAST_TEST=OFF \
     /project/csstaff/biddisco/src/octotiger
```

#########################################################################
\#\#\# #Everything below this line is old material that is kept for reference\
\#\#\# #Do not use it. Just take ideas from it
#########################################################################

### #HPX : disable logging, perf counters, parcelport, timer/IO pools. (Libfabric OFF)
```
cdb ; mkdir hpocto ; cd vhpocto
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
 $SRC/hpx
```
### HPX tutorial RelWithDebInfo + profiling APEX/papi/OTF2
```
cmake \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/pmaster \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS" \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DHPX_WITH_HWLOC=ON -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DHPX_WITH_MALLOC=JEMALLOC -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
    -DHPX_WITH_APEX=ON -DAPEX_WITH_OTF2=ON \
    -DHPX_WITH_APEX_NO_UPDATE=ON \
    -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
    -DHPX_WITH_PAPI=ON \
    -DPAPI_ROOT=$INSTALL_ROOT/papi/$PAPI_VER \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=OFF \
 -DHPX_PARCELPORT_LIBFABRIC_PROVIDER=gni \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=OFF \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DHPX_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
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
### libfabric settings for HPX on Cray
```
-DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
-DHPX_WITH_NETWORKING=ON \
-DLIBFABRIC_ROOT=$HOME/apps/daint/libfabric \
-DHPX_WITH_PARCELPORT_LIBFABRIC=ON \
-DHPX_WITH_PARCELPORT_MPI=OFF \
-DHPX_WITH_PARCELPORT_TCP=OFF \
-DHPX_WITH_PARCEL_COALESCING=OFF \
-DHPX_PARCELPORT_LIBFABRIC_ENDPOINT=RDM \
-DHPX_PARCELPORT_LIBFABRIC_MAX_PREPOSTS=256 \
-DHPX_PARCELPORT_LIBFABRIC_MEMORY_CHUNK_SIZE=4096 \
-DHPX_PARCELPORT_LIBFABRIC_MEMORY_COPY_THRESHOLD=4096 \
-DHPX_PARCELPORT_LIBFABRIC_PROVIDER=gni \
-DHPX_PARCELPORT_LIBFABRIC_THROTTLE_SENDS=32 \
-DHPX_PARCELPORT_LIBFABRIC_WITH_BOOTSTRAPPING=TRUE \
-DHPX_PARCELPORT_LIBFABRIC_WITH_DEV_MODE=ON \
-DHPX_PARCELPORT_LIBFABRIC_WITH_LOGGING=ON \
-DHPX_PARCELPORT_LIBFABRIC_WITH_PERFORMANCE_COUNTERS=OFF \
```

```
 -DHPX_WITH_IO_COUNTERS:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_ACTION_COUNTERS=OFF \
 -DHPX_WITH_PARCEL_PROFILING:BOOL=OFF \
 -DHPX_WITH_STACKTRACES:BOOL=OFF \
 -DHPX_WITH_THREAD_CUMULATIVE_COUNTS:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_THREAD_MANAGER_IDLE_BACKOFF:BOOL=OFF \
 -DHPX_WITH_THREAD_STEALING_COUNTS:BOOL=OFF \
 -DHPX_WITH_VERIFY_LOCKS:BOOL=OFF \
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

cmake \
 -DHPX_DIR=/scratch/snx3000/biddisco/build/hpx/lib/cmake/HPX/ \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DBoost_ADDITIONAL_VERSIONS=1.65 \
 /scratch/snx3000/biddisco/src/hvtkm/linear_algebra
```

## Portals
### NB. for project d69 installation use these directories
```
cd /scratch/snx3000/biddisco/d69/src/libev
./configure --prefix=/scratch/snx3000/biddisco/d69/apps/libev

cd /scratch/snx3000/biddisco/d69/src/portals4
./configure --prefix=/scratch/snx3000/biddisco/d69/apps/portals \
            --with-ev=/scratch/snx3000/biddisco/d69/apps/libev

cd /scratch/snx3000/biddisco/d69/build/fflib/
cmake \
  -DPORTALS_ROOT=/scratch/snx3000/biddisco/d69/apps/portals/ \
  -DCMAKE_INSTALL_PREFIX=/scratch/snx3000/biddisco/d69/apps/fflib \
  /scratch/snx3000/biddisco/d69/src/fflib/

srun -n 2 -C mc --time=05:00 /scratch/snx3000/biddisco/d69/build/fflib/bin/barrier 1000
FFCOLL: error 10 (/scratch/snx3000/biddisco/d69/src/fflib/src/ff.c:94) on 
PtlNIInit(PTL_IFACE_DEFAULT, PTL_NI_MATCHING | PTL_NI_LOGICAL, PTL_PID_ANY, NULL, NULL, &ni_logical)
```

### libev
```
git clone https://github.com/enki/libev.git
cd libev/
export INSTALL_ROOT=$HOME/apps/daint
./configure --prefix=$INSTALL_ROOT/libev
make install
```
### portals
```
git clone https://github.com/Portals4/portals4.git
cd portals4/
./autogen.sh
./configure --prefix=$INSTALL_ROOT/portals --with-ev=$INSTALL_ROOT/libev
make -j8 install
```
### fflib
```
wget http://spcl.inf.ethz.ch/Research/Parallel_Programming/FFlib/fflib-0.1.1.tar.gz
tar -xf fflib-0.1.1.tar.gz 
cd fflib/
export P4_INCLUDE_DIR=$HOME/apps/daint/portals/include/
export P4_LIB_DIR=$HOME/apps/daint/portals/lib/
export P4_TEST_DIR=/project/csstaff/biddisco/src/portals4/test
# use the cray compiler wrapper
export CC=/opt/cray/pe/craype/default/bin/cc
```
in Makefile delete the `CC=...` line and change line with `TARGET` to `TARGET  = libff.so`
then `make`
