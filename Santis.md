### using cray compiler wrappers
```
module load cudatoolkit/7.5.18-1.0502.10743.2.1
export CUDA_TOOLKIT_ROOT_DIR=/opt/nvidia/cudatoolkit7.5/7.5.18-1.0502.10743.2.1
export CXX=/opt/cray/craype/2.5.3/bin/CC
export CC=/opt/cray/craype/2.5.3/bin/cc
```

# Santis
### hwloc
```
wget --no-check-certificate http://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.1.tar.gz
tar -xzf hwloc-1.11.1.tar.gz
cd hwloc-1.11.1/
./configure --prefix=$HOME/apps/santis/hwloc-1.11.1
make install -j8
```

### jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/4.2.1/jemalloc-4.2.1.tar.bz2
tar -xjf jemalloc-4.2.1.tar.bz2
cd jemalloc-4.2.1/
./configure --prefix=$HOME/apps/santis/jemalloc-4.2.1
make install -j8
```

### Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.gz
tar -xzf boost_1_59_0.tar.gz
cd boost_1_59_0
./bootstrap.sh --prefix=${HOME}/apps/santis/boost-1_59_0
./b2 cxxflags="-std=c++11" --prefix=${HOME}/apps/santis/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### cpptest
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DBOOST_ROOT=${HOME}/apps/santis/boost-1_59_0 \
 -DBoost_INCLUDE_DIR=${HOME}/apps/santis/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=${HOME}/apps/santis/boost-1_59_0/lib \
 /project/csvis/biddisco/src/cpptest
```
### HPX
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_INCLUDE_DIR:PATH=${HOME}/apps/santis/jemalloc-4.2.1/include \
 -DJEMALLOC_LIBRARY:FILEPATH=${HOME}/apps/santis/jemalloc-4.2.1/lib/libjemalloc.so \
 -DBOOST_ROOT=${HOME}/apps/santis/boost-1_59_0 \
 -DBoost_INCLUDE_DIR=${HOME}/apps/santis/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=${HOME}/apps/santis/boost-1_59_0/lib \
 -DHPX_WITH_TESTS:BOOL=OFF \
 -DHPX_WITH_EXAMPLES:BOOL=OFF \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHWLOC_ROOT=${HOME}/apps/santis/hwloc-1.11.1 \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_CUDA=ON \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_TESTS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_TESTS_HEADERS=OFF \
 -DCUDA_NVCC_FLAGS=-std=c++11 \
  /project/csvis/biddisco/src/hpx

make -j8 examples.compute tests.unit.computeapi hello_compute_exe

```
## LibGeoDecomp
```
cmake \
  -DHPX_WITH_MALLOC=jemalloc \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=/scratch/daint/biddisco/santis/build/hpx \
  -DBOOST_ROOT=${HOME}/apps/santis/boost-1_59_0 \
  -DBoost_INCLUDE_DIR=${HOME}/apps/santis/boost-1_59_0/include/boost-1_59 \
  -DBoost_LIBRARY_DIR=${HOME}/apps/santis/boost-1_59_0/lib \
  -DWITH_TYPEMAPS=false \
  -DWITH_BOOST_SERIALIZATION=false \
  -DWITH_QT=false \
  /scratch/daint/biddisco/src/libgeodecomp
```
```
make -j10 geodecomp
```
## NBody Demo
```
cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="/scratch/daint/biddisco/santis/build/hpx;/scratch/daint/biddisco/santis/build/lgd" \
  -DHPX_WITH_MALLOC=jemalloc \
  /scratch/daint/biddisco/src/nbody_demo
```
use these settings when running
```
--hpx:run-hpx-main -Inbody.hostUpdateGroups!=2
```

