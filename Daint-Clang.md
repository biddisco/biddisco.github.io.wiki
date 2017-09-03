# Daint

## prerequisites
```
module unload PrgEnv-cray
module unload PrgEnv-gnu

# assuming clang is compiled and installed in /users/biddisco/apps/daint/llvm
export CLANG_ROOT=/users/biddisco/apps/daint/llvm
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -std=c++17 -stdlib=libc++ -I$CLANG_ROOT/include/c++/v1"
export LDFLAGS="-L$CLANG_ROOT/lib -rpath $CLANG_ROOT/lib -std=c++17 -stdlib=libc++"
#
export CC=$CLANG_ROOT/bin/clang
export CXX=$CLANG_ROOT/bin/clang++
export CPP=$CLANG_ROOT/bin/clang-cpp
#
export PATH=$CLANG_ROOT/bin:$PATH
export LD_LIBRARY_PATH=$CLANG_ROOT/lib:$LD_LIBRARY_PATH

# for cuda, not yet tested
export FLAGS="--cuda-path=$CUDATOOLKIT_HOME \
    -L$CUDATOOLKIT_HOME/lib64 \
    -L$CUDATOOLKIT_HOME/extras/CUPTI/lib64 \
    -Wl,--as-needed -Wl,-lcupti -Wl,-lcudart -Wl,--no-as-needed \
    -L/opt/cray/nvidia/default/lib64 \
    -L/opt/cray/nvidia/default/lib64 \
-lcuda"

# our build directory root for all clang compiled projects in one place 
alias cdb='cd $SCRATCH/build/clang'
export BUILD_ROOT=$SCRATCH/build/clang

# Apex output for HPX
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

# Versions
INSTALL_ROOT=$HOME/apps/daint/clang
HWLOC_VER=1.11.7
JEMALLOC_VER=5.0.1
OTF2_VER=2.0
BOOST_VER=1.65.0
BOOST_SUFFIX=1_65_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1
```

### #Compile clang (and other tools needed in one pass)
```
# Skip this step if clang is already built
# Note that you will need module load PrgEnv-gnu when building clang
cdb
git clone https://github.com/llvm-project/llvm-project-20170507/llvm-project
cd llvm-project
git config branch.master.rebase true
mkdir llvm-build && cd llvm-build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$CLANG_ROOT -DLLVM_ENABLE_PROJECTS="clang;libcxx;libcxxabi" -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" $BUILD_ROOT/llvm-project/llvm
```

### #Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 toolset=clang cxxflags="$CXXFLAGS -D_LIBCPP_ENABLE_CXX17_REMOVED_AUTO_PTR" linkflags="$LDFLAGS" --prefix=$BOOST_ROOT --layout=versioned threading=multi link=shared variant=release address-model=64 --without-mpi --without-python -j8 install
```

### #cpptest (basic compiler/cmake/boost test project to check all ok)
```
# if this produces working binaries, then 99% of problems are solved
cdb
git clone https://github.com/biddisco/cpptest.git
cd cpptest
mkdir build
cd build
cmake \
 -DCMAKE_CXX_COMPILER=$CXX \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDFLAGS" \
 -DBOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER \
 -DBoost_COMPILER=-clang60 \
 ..
make -j
```

### #hwloc
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER
make -j8 install
```

### #jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh
./configure --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```

### OTF2 (for APEX)
```
wget http://www.vi-hps.org/upload/packages/otf2/otf2-2.0.tar.gz
tar -xzf otf2-2.0.tar.gz
cd otf2-2.0/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```
### PAPI 
```
wget http://icl.utk.edu/projects/papi/downloads/papi-${PAPI_VER}.tar.gz
tar -xzf papi-${PAPI_VER}.tar.gz
cd papi-${PAPI_VER}
./configure --prefix=$INSTALL_ROOT/papi/$PAPI_VER --enable-shared
```

### HPX - clang
```
cmake \
 -DCMAKE_INSTALL_PREFIX=$INSTALL_ROOT/hpx \
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_CXX_COMPILER=$CXX \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDFLAGS" \
 -DHPX_WITH_CUDA=On \
 -DHPX_WITH_CUDA_CLANG=On \
 -DHPX_WITH_HWLOC:BOOL=ON \
 -DHWLOC_ROOT=$INSTALL_ROOT/hwloc/$HWLOC_VER \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_ROOT=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER \
 -DBOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER \
 -DBoost_COMPILER=-clang60 \
 -DOTF2_ROOT=$INSTALL_ROOT/otf2/$OTF2_VER \
 -DHPX_WITH_TESTS:BOOL=ON \
 -DHPX_WITH_TESTS_BENCHMARKS:BOOL=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD:BOOL=OFF \
 -DHPX_WITH_TESTS_HEADERS:BOOL=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS:BOOL=ON \
 -DHPX_WITH_TESTS_UNIT:BOOL=ON \
 -DHPX_WITH_EXAMPLES:BOOL=ON \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DHPX_WITH_PAPI:BOOL=OFF \
 -DHPX_WITH_APEX:BOOL=OFF \
 -DAPEX_WITH_OTF2:BOOL=OFF \
 -DHPX_WITH_THREAD_IDLE_RATES:BOOL=OFF \
 -DHPX_WITH_MAX_CPU_COUNT=256 \
 -DHPX_WITH_MORE_THAN_64_THREADS=ON \
 /project/csvis/biddisco/src/hpx
```
## old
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

make -j8 osu_latency_exe network_storage_exe hello_world_exe
make -j8 tests.unit tests.regressions examples install
```
