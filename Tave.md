```sh
export LDFLAGS=-dynamic
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -std=c++17"
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC
```

```sh
# Versions

INSTALL_ROOT=$HOME/apps/tave
HWLOC_VER=2.0.3
JEMALLOC_VER=5.1.0
OTF2_VER=2.1.1
BOOST_VER=1.65.0
BOOST_SUFFIX=1_65_0
BOOST_ROOT=$INSTALL_ROOT/boost/$GCC_version/$BOOST_VER
PAPI_VER=5.5.1
VC_VER=1.4.1
HDF5_VER=1.10.4
```

### #libfabric
```sh
cdc
cd libfabric

# if problems with autoconf, rerun the full toolchain

libtoolize --force
aclocal
autoheader
automake --force-missing --add-missing
autoconf

./configure --prefix=$INSTALL_ROOT/libfabric --disable-verbs --disable-sockets --disable-usnic --disable-udp --disable-rxm --disable-rxd
make -j install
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
### #Boost
```sh
cdb
wget netcologne.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags=$CXXFLAGS cflags=$CFLAGS --prefix=$BOOST_ROOT --layout=system threading=multi link=shared variant=release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```
### #OTF2 (for APEX)
```sh
cdb
wget http://www.vi-hps.org/upload/packages/otf2/otf2-$OTF2_VER.tar.gz
tar -xzf otf2-$OTF2_VER.tar.gz
cd otf2-$OTF2_VER/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```

```sh
cmake \
 -DCMAKE_TOOLCHAIN_FILE=/project/csstaff/biddisco/src/hvtkm/hpx/cmake/toolchains/CrayKNL.cmake \
 -DCMAKE_BUILD_TYPE="Release" \
 -DHPX_WITH_DATAPAR_VC=ON \
 -DHPX_WITH_DATAPAR_VC_NO_LIBRARY=ON \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=ON \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 -DSUBPROJECT_HPX=ON \
 -DSUBPROJECT_Vc=OFF \
 -DSUBPROJECT_octotiger=ON \
 -DOCTOTIGER_WITH_SILO=OFF \
 /project/csstaff/biddisco/src/hvtkm/
```

### HPX Benchmarking
```sh
cdb
cd hpx
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/master \
 -DCMAKE_CXX_FLAGS=$CXXFLAGS \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_NETWORKING=OFF \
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
 /project/csstaff/biddisco/src/hpx
```