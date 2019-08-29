###### updated 29/08/2019
### #environment
```
# setup versions we will use
GCC_version=9.1.0
CMAKE_version=3.15.2
MPI_version=7.7.2

# Versions
INSTALL_ROOT=$HOME/apps/gcc/$GCC_version

HWLOC_VER=2.0.4
JEMALLOC_VER=5.1.0
OTF2_VER=2.1.1
BOOST_VER=1.68.0
BOOST_SUFFIX=1_68_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1
VC_VER=1.4.1
HDF5_VER=1.10.4

module unload gcc 
module load   gcc/$GCC_version
module load   cmake/$CMAKE_version
module load cuda

export CC=gcc
export CXX=g++
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -mcpu=power9 -mtune=power9 -ffast-math -std=c++17"
export LDFLAGS=-dynamic
export LDCXXFLAGS="$LDFLAGS -std=c++17"
```
### #Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=system threading=multi link=shared variant=release architecture=power address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```
### #cpptest
```
git clone git@github.com:biddisco/cpptest.git
cmake -DBOOST_ROOT=$BOOST_ROOT ~/src/cpptest/
```
### #hwloc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v2.0/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
# cuda ?
# export CPPFLAGS='-I/opt/cuda/include'
# export LDFLAGS='-L/opt/cuda/lib64 -L/usr/lib64/nvidia'
# ./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER  --enable-cuda
# no cuda
./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER 
make -j8 install
```
```
# example of 1 node layout
jsrun -n 1 -a 1 -c 42 -r 1 -l CPU-CPU -d cyclic -b rs ~/apps/gcc/9.1.0/hwloc/2.0.4/bin/lstopo
```
### #jemalloc
```
cdb
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```
### #libfabric
```
cdc
git clone git@github.com:ofiwg/libfabric.git
cd libfabric
./autogen.sh
cdb
cd libfabric
$SRC/libfabric/configure --prefix=$INSTALL_ROOT/libfabric --enable-verbs --disable-gni --disable-usnic --disable-udp --disable-rxm --disable-rxd
make -j install
```
```
# example of 1 node providers
jsrun -n 1 -a 1 -c 42 -r 1 -l CPU-CPU -d cyclic -b rs ~/build/libfabric/util/fi_info
```
### #HPX (release, benchmarking)
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/ \
 -DHPX_WITH_MAX_CPU_COUNT=128 \
 -DHPX_WITH_CXX17=ON \
 -DCMAKE_CXX_FLAGS=$CXXFLAGS \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_NETWORKING=OFF \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
  $HOME/src/hpx
```