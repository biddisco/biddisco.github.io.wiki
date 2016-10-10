# Dora
### hwloc
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.4.tar.gz
tar -xzf hwloc-1.11.4.tar.gz
cd hwloc-1.11.4
./configure --prefix=/apps/dora/UES/hwloc/1.11.4/gnu_530
make -j8 install
```

### jemalloc
```
see https://github.com/jemalloc/jemalloc/releases
tar -xzf jemalloc-4.2.1.tar.gz
cd jemalloc-4.2.1
./autogen.sh --prefix=/apps/dora/UES/jemalloc/4.2.1/gnu_530
make -j8 -k install
```

### Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/1.61.0/boost_1_61_0.tar.gz
tar -xzf boost_1_61_0.tar.gz
cd boost_1_61_0
./bootstrap.sh --prefix=/apps/dora/UES/boost/1.61.0/gnu_530
./b2 cxxflags="-std=c++11" --prefix=/apps/dora/UES/boost/1.61.0/gnu_530 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### cpptest
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DBOOST_ROOT=/apps/dora/UES/boost/1.61.0/gnu_530 \
 -DBoost_INCLUDE_DIR=/apps/dora/UES/boost/1.61.0/gnu_530/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=/apps/dora/UES/boost/1.61.0/gnu_530/lib \
 /project/csvis/biddisco/src/cpptest
```
### OTF2
```
wget http://www.vi-hps.org/upload/packages/otf2/otf2-2.0.tar.gz
tar -xzf otf2-2.0.tar.gz
cd otf2-2.0/
./configure --prefix=/apps/dora/UES/otf2/2.0/gnu_530 --enable-shared
make -j8 install
```
### HPX Profiling
```
cmake \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo \
 -DCMAKE_INSTALL_PREFIX=/apps/dora/UES/hpx/0.9.99/gnu_530/profiling \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHWLOC_ROOT=/apps/dora/UES/hwloc/1.11.4/gnu_530 \
 -DHPX_WITH_HWLOC=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_ROOT=/apps/dora/UES/jemalloc/4.2.1/gnu_530 \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DHPX_WITH_TESTS=ON -DHPX_WITH_TESTS_BENCHMARKS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF -DHPX_WITH_TESTS_HEADERS=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS=ON -DHPX_WITH_TESTS_UNIT=ON \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_PARCELPORT_MPI=ON -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED=ON \
 -DHPX_WITH_PAPI=ON \
 -DHPX_WITH_APEX=ON -DAPEX_WITH_PAPI=ON \
 -DAPEX_WITH_OTF2=ON  \
 -DOTF2_ROOT=/apps/daint/otf2/2.0/gnu_530 \
 -DHPX_WITH_THREAD_IDLE_RATES=ON \
 /apps/daint/hpx/src/hpx
```
### HDF5
```
wget https://support.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.17.tar.gz
tar -xzf hdf5-1.8.17.tar.gz
cd hdf5-1.8.17
mkdir build
cd build
cmake -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DALLOW_UNSUPPORTED=ON \
 -DHDF5_ENABLE_PARALLEL:BOOL=ON \
 -DHDF5_BUILD_CPP_LIB:BOOL=ON \
 -DCMAKE_INSTALL_PREFIX=/apps/dora/UES/hdf5/1.8.17/gnu_530 \
 ..
make -j8 install
```
