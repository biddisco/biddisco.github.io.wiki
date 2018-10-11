## Greina - x86 - gcc
```
INSTALL_ROOT=$HOME/apps/x86/gcc

module load gcc/7.2.0
export CC=gcc
export CXX=g++
export CPP=g++

export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -march=native -mtune=native -ffast-math -std=c++14"
export LDFLAGS=""
export LDCXXFLAGS="$LDFLAGS -std=c++14"

BOOST_VER=1.67.1
BOOST_SUFFIX=1_67_1
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
Boost_COMPILER=-gcc72
HWLOC_VER=2.0.2
JEMALLOC_VER=5.1.0
OTF2_VER=2.0
PAPI_VER=5.5.1
```
### #Boost
```
cdb
wget netcologne.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="$CXXFLAGS" linkflags="$LDCXXFLAGS" --prefix=$INSTALL_ROOT/boost/$BOOST_VER --without-mpi --without-python --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

### #cpptest
```
cmake -DCMAKE_CXX_FLAGS=$CXXFLAGS -DCMAKE_BUILD_TYPE=Release -DBOOST_ROOT=$BOOST_ROOT -DBoost_COMPILER=$Boost_COMPILER ~/src/cpptest/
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
./autogen.sh --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```
### #OTF2 (for APEX)
```
cdb
wget http://www.vi-hps.org/upload/packages/otf2/otf2-$OTF2_VER.tar.gz
tar -xzf otf2-$OTF2_VER.tar.gz
cd otf2-$OTF2_VER/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```

#########################
### setup for POWER architecture nodes using Clang
#########################
```
INSTALL_ROOT=$HOME/apps

# GCC
export PATH=$HOME/apps/gcc/bin:$PATH
export LD_LIBRARY_PATH=$HOME/apps/gcc/lib64/:$LD_LIBRARY_PATH
export CC=$HOME/apps/gcc/bin/gcc
export CXX=$HOME/apps/gcc/bin/g++
export CXXFLAGS="-fPIC -mtune=native -mcpu=native -ffast-math -std=c++14"
export CFLAGS=-fPIC
export LDFLAGS=""
export LDCXXFLAGS="$LDFLAGS -std=c++14"

# Clang compiled and installed in $HOME/apps/llvm
export CLANG_ROOT=$HOME/apps/llvm
export PATH=$HOME/apps/llvm/bin:$PATH
export CC=$CLANG_ROOT/bin/clang
export CXX=$CLANG_ROOT/bin/clang++
export CPP=$CLANG_ROOT/bin/clang-cpp

export CXXFLAGS="-fPIC -mtune=native -ffast-math -std=c++17 -stdlib=libc++ -I$CLANG_ROOT/include/c++/v1"
export LDFLAGS="-lpthread -L$CLANG_ROOT/lib -rpath $CLANG_ROOT/lib"
export LDCXXFLAGS="$LDFLAGS -std=c++17 -stdlib=libc++"

# if using sanitzer
export CXXFLAGS="-fPIC -fsanitize=address -mtune=native -ffast-math -std=c++17 -stdlib=libc++ -I$CLANG_ROOT/include/c++/v1"
export LDFLAGS=" -fsanitize=address -lpthread -L$CLANG_ROOT/lib -rpath $CLANG_ROOT/lib"
export LDCXXFLAGS="$LDFLAGS -std=c++17 -stdlib=libc++"

# Apex output
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

HWLOC_VER=1.11.10
JEMALLOC_VER=5.1.0
OTF2_VER=2.0
BOOST_VER=1.67.0
BOOST_SUFFIX=1_67_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1
```

### #Compile clang (and other tools needed in one pass)
```
# Skip this step if clang is already built
# Note that you will need CC=gcc, CXX=g++ when building clang
cdb
git clone --depth 1 https://github.com/llvm-project/llvm-project-20170507 llvm-project
cd llvm-project
git config branch.master.rebase true
mkdir llvm-build && cd llvm-build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$CLANG_ROOT -DLLVM_ENABLE_PROJECTS="clang;libcxx;libcxxabi;compiler-rt" -DLLVM_TARGETS_TO_BUILD="PowerPC;NVPTX" ../llvm
make -j install
```

### Boost
```
cdb
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh --with-toolset=clang
# --layout=versioned

# CLANG
./b2 toolset=clang architecture=power cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=tagged threading=multi link=shared variant=debug,release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install

# GCC
./b2 toolset=gcc architecture=power cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=tagged threading=multi link=shared variant=debug,release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```

### HWLoc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER
make -j8 install
```

### jemalloc
```
cdb
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh
./configure --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```

### cpptest
```
# for debugging add -DBoost_DEBUG=OFF
#  -DBoost_COMPILER=-clang70 \

cmake \
  -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
  -DBOOST_ROOT=$HOME/apps/boost/$BOOST_VER \
  -DBoost_ADDITIONAL_VERSIONS=$BOOST_VER \
  ~/src/cpptest/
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
 -DCMAKE_BUILD_TYPE=RelWithDebInfo \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx/rmaster \
 -DHPX_WITH_CXX17=ON \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDCXXFLAGS" \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBoost_ADDITIONAL_VERSIONS=$BOOST_VER \
 -DBOOST_ROOT=$HOME/apps/boost/$BOOST_VER \
 -DBoost_COMPILER=-clang70 \
 -DBoost_DEBUG=OFF  \
 -DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DHPX_WITH_PARCELPORT_LIBFABRIC:BOOL=OFF \
 -DHPX_WITH_GENERIC_CONTEXT_COROUTINES=ON \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 -DDART_TESTING_TIMEOUT:STRING=60 \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_TESTS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_TESTS_HEADERS=OFF \
 -DHPX_WITH_DYNAMIC_HPX_MAIN=OFF \
 ~/src/hpx
```

### test hpx compute
```
make -j8 -k examples.compute tests.unit.computeapi hello_compute_exe stream_exe iostreams_component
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
  -DCMAKE_CXX_FLAGS=-std=c++11 \
  -DHDF5_DIR=~/apps/hdf5/share/cmake/hdf5 \
  -DMPI_LIBRARY=~/apps/mpich-3.2/lib/libmpi.so \
  -DMPI_C_LIBRARIES=~/apps/mpich-3.2/lib/libmpi.so \
  -DMPI_CXX_LIBRARIES=~/apps/mpich-3.2/lib/libmpichcxx.so \
  -DMPI_INCLUDE_PATH=~/apps/mpich-3.2/include \
  -DBOOST_ROOT=/users/biddisco/apps/boost-1_59_0 \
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
