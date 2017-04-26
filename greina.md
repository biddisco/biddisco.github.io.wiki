# Greina

### setup
```
module load MVAPICH2/2.2b-GCC-5.3.0
module load cuda80
```

### Boost
```
 ./bootstrap.sh --prefix=$HOME/apps/boost-1_59_0
./b2 cxxflags="-std=c++14" --prefix=$HOME/apps/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

### HWLoc
```
wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.3.tar.gz
tar -xzf hwloc-1.11.3.tar.gz
cd hwloc-1.11.3
./configure --prefix=${HOME}/apps/hwloc-1.11.3
make -j8 install
```

### jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/4.2.1/jemalloc-4.2.1.tar.bz2
tar -xjf jemalloc-4.2.1.tar.bz2
cd jemalloc-4.2.1
./configure --prefix=${HOME}/apps/jemalloc-4.2.1
make -j8 install
```

### Linear Algebra
```
cmake \
 -DMKL_ROOT=$MKLROOT \
 -DHPX_DIR=$HOME/build/hvtkm/HPX/lib/cmake/HPX/ \
 -DBOOST_ROOT=/users/biddisco/apps/boost/1.63.0 \
 -DBoost_ADDITIONAL_VERSIONS=1.63 \
 $HOME/src/hvtkm/linear_algebra
```

### HPX with cuda
```
CPU=$(grep CPU /proc/cpuinfo | tail -n 1 | sed -n -e 's/^.*CPU //p' | sed -e 's/ /-/g')

cmake \
 -DSITE:STRING="cirra-gcc-5.3.0-$CPU" \
 -DCMAKE_BUILD_TYPE=Debug \
 -DHPX_WITH_NATIVE_TLS=ON \
 -DPYTHON_EXECUTABLE=/usr/bin/python \
 -DHPX_WITH_MALLOC=jemalloc \
 -DJEMALLOC_ROOT=/users/biddisco/apps/jemalloc-4.2.1 \
 -DBOOST_ROOT=/users/biddisco/apps/boost-1_59_0 \
 -DBoost_COMPILER=-gcc53 \
 -DBoost_LIB_PREFIX:CACHE:STRING=lib \
 -DBoost_DEBUG=OFF \
 -DHWLOC_ROOT=/users/biddisco/apps/hwloc-1.11.3 \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DCMAKE_CXX_FLAGS="-std=c++11" \
 -DDART_TESTING_TIMEOUT:STRING=60 \
 -DHPX_WITH_CUDA=ON \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_TESTS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_TESTS_HEADERS=OFF \
 -DCUDA_TOOLKIT_ROOT_DIR=/cm/shared/apps/cuda-8/ \
 ~/src/hpx
```

### test hpx compute
```
make -j8 -k examples.compute tests.unit.computeapi hello_compute_exe stream_exe iostreams_component
```

### cpptest
```
cmake \
  -DCMAKE_CXX_FLAGS=-std=c++14 \
  -DMPI_C_LIBRARIES=~/apps/mpich-3.2/lib/libmpi.so \
  -DMPI_C_INCLUDE_PATH=~/apps/mpich-3.2/include \
  -DMPI_CXX_LIBRARIES=~/apps/mpich-3.2/lib/libmpichcxx.so \
  -DMPI_CXX_INCLUDE_PATH=~/apps/mpich-3.2/include \
  -DMPI_INCLUDE_PATH=~/apps/mpich-3.2/include \
  -DBOOST_ROOT=/users/biddisco/apps/boost-1_59_0 \
  -DBoost_COMPILER=-gcc53 \
  -DBoost_LIB_PREFIX:CACHE:STRING=lib \
  -DBoost_DEBUG=OFF  \
  ~/src/cpptest/
```

### hvtkm
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DHPX_WITH_MALLOC=jemalloc \
 -DJEMALLOC_ROOT=/users/biddisco/apps/jemalloc-4.2.1 \
 -DBOOST_ROOT=/users/biddisco/apps/boost-1_59_0 \
 -DBoost_COMPILER=-gcc53 \
 -DBoost_LIB_PREFIX:CACHE:STRING=lib \
 -DBoost_DEBUG=OFF \
 -DHWLOC_ROOT=/users/biddisco/apps/hwloc-1.11.3 \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED:BOOL=ON \
 -DCMAKE_CXX_FLAGS="-std=c++14" \
 -DDART_TESTING_TIMEOUT:STRING=60 \
 -DHPX_WITH_CUDA=OFF \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=OFF \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DSUBPROJECT_VTKm:BOOL=OFF \
 -DSUBPROJECT_vtkmtest:BOOL=OFF \
 -DSUBPROJECT_spin_glass_solver:BOOL=OFF \
 -DSUBPROJECT_HPX_Sort:BOOL=OFF \
 -DSUBPROJECT_hpxsplat:BOOL=OFF \
 -DSUBPROJECT_HPX_linalg:BOOL=ON \
 -DHPX_WITH_PARCELPORT_VERBS:BOOL=ON \
 -DHPX_PARCELPORT_VERBS_DEVICE:STRING=mlx5_0 \
 -DHPX_PARCELPORT_VERBS_INTERFACE:STRING=ib0 \
 -DHPX_PARCELPORT_VERBS_WITH_LOGGING:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
 -DHDF5_DIR=/users/biddisco/apps/hdf5-1.8.17/share/cmake \
 -DSUBPROJECT_spin_glass_solver:BOOL=OFF \
 -DSUBPROJECT_octotiger:BOOL=ON \
 -DHPX_WITH_DATAPAR_VC=On \
 -DOCTOTIGER_WITH_SILO:BOOL=OFF \
 ~/src/hvtkm
```
### hlinalg
```
cmake \
  -DCMAKE_CXX_FLAGS=-std=c++14 \
  -DHDF5_DIR=~/apps/hdf5/share/cmake/hdf5 \
  -DMPI_LIBRARY=~/apps/mpich-3.2/lib/libmpi.so \
  -DMPI_C_LIBRARIES=~/apps/mpich-3.2/lib/libmpi.so \
  -DMPI_CXX_LIBRARIES=~/apps/mpich-3.2/lib/libmpichcxx.so \
  -DMPI_INCLUDE_PATH=~/apps/mpich-3.2/include \
  -DBOOST_ROOT=/users/biddisco/apps/boost-1_59_0 \
  -DBoost_COMPILER=-gcc53 \
  -DBoost_LIB_PREFIX:CACHE:STRING=lib \
  -DBoost_DEBUG=OFF \
  ~/src/hlinalg/ 
```
### FastCodeML
```
cmake -DUSE_HPX:BOOL=ON -DUSE_MPI:BOOL=OFF -DUSE_OPENMP:BOOL=OFF -DINCLUDE_DIR_NLOPT=~/apps/nlopt-2.4.2/include/ -DLINK_DIR_NLOPT=~/apps/nlopt-2.4.2/lib/  -DBOOST_ROOT=/users/biddisco/apps/boost-1_57_0 -DBoost_COMPILER=-gcc48  -DBoost_LIB_PREFIX:CACHE:STRING=lib  -DBoost_DEBUG=OFF -DHPX_IGNORE_COMPILER_COMPATIBILITY=ON -DLINK_DIR_LAPACK=/cm/shared/apps/lapack/gcc/64/3.5.0 -DLINK_DIR_BLAS=/cm/shared/apps/blas/gcc/1/lib64 -DCMAKE_EXE_LINKER_FLAGS="-llapack -lblas" ~/src/fastcodeml/
```
### PAPI
```
wget http://icl.cs.utk.edu/projects/papi/downloads/papi-5.4.1.tar.gz
tar -xzf papi-5.4.1.tar.gz
cd papi-5.4.1
./configure --prefix=/users/biddisco/apps/papi-5.4.1
```
### OTF2 (use 1.2.1 not later 1.5.1 or 2.x)
```
wget http://www.vi-hps.org/upload/packages/otf2/otf2-1.2.1.tar.gz
tar -xzf otf2-1.2.1.tar.gz
./configure --prefix=/users/biddisco/apps/otf2-1.2.1

```
### TAU
```
# download the latest TAU release
wget http://www.cs.uoregon.edu/research/paracomp/tau/tauprofile/dist/tau_latest.tar.gz
# expand the tar file
tar -xvzf tau_latest.tar.gz
cd tau-2.25
# configure TAU
./configure -PROFILE -TRACE -pthread -papi=/users/biddisco/apps/papi-5.4.1 -otf=/users/biddisco/apps/otf2-1.2.1 -prefix=/users/biddisco/apps/tau-2.25
# build
make -j install
```
### Silo
```
wget https://wci.llnl.gov/content/assets/docs/simulation/computer-codes/silo/silo-4.10.2/silo-4.10.2.tar.gz
tar -zxf silo-4.10.2.tar.gz
cd silo-4.10.2
./configure LDFLAGS=-l/cm/shared/apps/easybuild/software/MVAPICH2/2.2b-GCC-5.3.0/lib/libmpi.so CFLAGS=-I/cm/shared/apps/easybuild/software/MVAPICH2/2.2b-GCC-5.3.0/include --prefix=${HOME}/apps/silo-4.10.2 --with-hdf5=${HOME}/apps/hdf5-1.8.12/include,${HOME}/apps/hdf5-1.8.12/lib
```
