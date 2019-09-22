## prerequisites
```
GCC_version=8.3.0
CMAKE_version=3.15.0

# Install location
INSTALL_ROOT=$HOME/apps/gcc/$GCC_version

# Versions
HWLOC_VER=2.0.4
JEMALLOC_VER=5.1.0
OTF2_VER=2.1.1
BOOST_VER=1.68.0
BOOST_SUFFIX=1_68_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1

# Modules
module load   gcc/$GCC_version
module load   cmake/$CMAKE_version

#
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -march=native -mtune=native -ffast-math -std=c++${CXX_STANDARD}  -fno-omit-frame-pointer"
export LDFLAGS=""
export LDCXXFLAGS="$LDFLAGS -std=c++${CXX_STANDARD}"
export CXX=g++
export CC=gcc

# Apex output
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

# defaults for JB
export SRC=$HOME/src/
export BLD=$HOME/build/

# Aliases
alias cds='cd $SCRATCH'
alias cdc='cd $SRC'
alias cdb='cd $BLD'

```
### #Boost
```
cdb
wget https://dl.bintray.com/boostorg/release/$BOOST_VER/source/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=versioned threading=multi link=shared variant=debug,release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```
### #hwloc
```
cdb
wget --no-check-certificate https://download.open-mpi.org/release/hwloc/v2.0/hwloc-$HWLOC_VER.tar.gz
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
### #HPX RelWithDebInfo
```
cmake \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo        \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS"            \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS"   \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DHPX_WITH_MALLOC=JEMALLOC                  \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DHPX_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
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