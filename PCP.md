# JULIA
### hwloc
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.4.tar.gz
tar -xzf hwloc-1.11.4.tar.gz
cd hwloc-1.11.4
./configure --prefix=/gpfs/homeb/pcp0/pcp0010/apps/hwloc/1.11.4/gnu_610
make -j8 install
```

### jemalloc
```
see https://github.com/jemalloc/jemalloc/releases
tar -xzf jemalloc-4.2.1.tar.gz
cd jemalloc-4.2.1
./autogen.sh --prefix=/gpfs/homeb/pcp0/pcp0010/apps/jemalloc/4.2.1/gnu_610
make -j8 -k install
```

### Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/1.61.0/boost_1_61_0.tar.gz
tar -xzf boost_1_61_0.tar.gz
cd boost_1_61_0
./bootstrap.sh --prefix=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610
./b2 cxxflags="-std=c++11" --prefix=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### cpptest
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DBOOST_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610 \
 -DBoost_INCLUDE_DIR=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610/include/boost-1_61 \
 -DBoost_LIBRARY_DIR=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610/lib \
 /gpfs/homeb/pcp0/pcp0010/src/cpptest
```
### OTF2
```
wget http://www.vi-hps.org/upload/packages/otf2/otf2-2.0.tar.gz
tar -xzf otf2-2.0.tar.gz
cd otf2-2.0/
./configure --prefix=/gpfs/homeb/pcp0/pcp0010/apps/otf2/2.0/gnu_610 --enable-shared
make -j8 install
```
### HPX Profiling
```
cmake \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo \
 -DCMAKE_INSTALL_PREFIX=/gpfs/homeb/pcp0/pcp0010/apps/hpx/0.9.99/gnu_610/profiling \
 -DCMAKE_CXX_FLAGS=-std=c++14 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DHWLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/hwloc/1.11.4/gnu_610 \
 -DHPX_WITH_HWLOC=ON \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/jemalloc/4.2.1/gnu_610 \
 -DBOOST_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610 \
 -DHPX_WITH_TESTS=ON -DHPX_WITH_TESTS_BENCHMARKS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF -DHPX_WITH_TESTS_HEADERS=OFF \
 -DHPX_WITH_TESTS_REGRESSIONS=ON -DHPX_WITH_TESTS_UNIT=ON \
 -DHPX_WITH_EXAMPLES=ON \
 -DHPX_WITH_PARCELPORT_MPI=ON -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED=ON \
 -DHPX_WITH_PAPI=ON \
 -DHPX_WITH_APEX=ON -DAPEX_WITH_PAPI=ON \
 -DAPEX_WITH_OTF2=ON  \
 -DOTF2_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/otf2/2.0/gnu_610 \
 -DHPX_WITH_THREAD_IDLE_RATES=ON \
 -DHPX_WITH_PARCELPORT_VERBS=ON -DHPX_PARCELPORT_VERBS_DEVICE=hfi1_0 -DHPX_PARCELPORT_VERBS_INTERFACE=ib0 \
 /gpfs/homeb/pcp0/pcp0010/src/hvtkm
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
 -DCMAKE_INSTALL_PREFIX=/gpfs/homeb/pcp0/pcp0010/apps/hdf5/1.8.17/gnu_610 \
 ..
make -j8 install
```

### Superproject
```
cmake  -DCMAKE_BUILD_TYPE=Release  -DCMAKE_INSTALL_PREFIX=/gpfs/homeb/pcp0/pcp0010/apps/hpx/0.9.99/gnu_610/profiling  -DCMAKE_CXX_FLAGS=-std=c++11  -DCMAKE_EXE_LINKER_FLAGS=-dynamic  -DHWLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/hwloc/1.11.4/gnu_610  -DHPX_WITH_HWLOC=ON  -DHPX_WITH_MALLOC=JEMALLOC  -DJEMALLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/jemalloc/4.2.1/gnu_610  -DBOOST_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610  -DHPX_WITH_TESTS=ON -DHPX_WITH_TESTS_BENCHMARKS=ON  -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF -DHPX_WITH_TESTS_HEADERS=OFF  -DHPX_WITH_TESTS_REGRESSIONS=ON -DHPX_WITH_TESTS_UNIT=ON  -DHPX_WITH_EXAMPLES=ON  -DHPX_WITH_PARCELPORT_MPI=ON -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED=ON  -DHPX_WITH_PAPI=OFF  -DHPX_WITH_APEX=OFF -DAPEX_WITH_PAPI=OFF  -DAPEX_WITH_OTF2=OFF   -DOTF2_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/otf2/2.0/gnu_610  -DHPX_WITH_THREAD_IDLE_RATES=ON -DSUBPROJECT_vtkmtest:BOOL=OFF -DSUBPROJECT_spin_glass_solver:BOOL=OFF -DSUBPROJECT_hpxsplat:BOOL=OFF -DSUBPROJECT_VTKm:BOOL=OFF -DSUBPROJECT_HPX_sort:BOOL=OFF -DSUBPROJECT_HPX_linalg:BOOL=OFF -DSUBPROJECT_Blaze:BOOL=OFF -DHPX_WITH_DATAPAR_VC=ON -DOCTOTIGER_WITH_SILO:BOOL=OFF /gpfs/homeb/pcp0/pcp0010/src/greina-hvtkm/
```
# Intel Compiler
### HWloc
```
### hwloc
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.5.tar.gz
tar -xzf hwloc-1.11.5.tar.gz
cd hwloc-1.11.5
./configure --prefix=/gpfs/homeb/pcp0/pcp0010/apps/hwloc/1.11.5/intel
make -j8 install
```
### jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/4.4.0/jemalloc-4.4.0.tar.bz2
tar -xjf jemalloc-4.4.0.tar.bz2
cd jemalloc-4.4.0
./autogen.sh --prefix=/gpfs/homeb/pcp0/pcp0010/apps/jemalloc/4.4.0/intel
make -j8 -k install
```
### Boost
```
wget https://netix.dl.sourceforge.net/project/boost/boost/1.63.0/boost_1_63_0.tar.gz
tar -xzf boost_1_63_0.tar.gz
cd boost_1_63_0
./bootstrap.sh --prefix=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.63.0/intel
./b2 cxxflags="-std=c++11" --prefix=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.63.0/intel --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### cpptest
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
 -DBOOST_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.63.0/intel \
 -DBoost_INCLUDE_DIR=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.63.0/intel/include/boost-1_63 \
 -DBoost_LIBRARY_DIR=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.63.0/intel/lib \
 /gpfs/homeb/pcp0/pcp0010/src/cpptest
```

### Superproject
```
cmake  -DCMAKE_BUILD_TYPE=Release  -DCMAKE_INSTALL_PREFIX=/gpfs/homeb/pcp0/pcp0010/apps/hpx/0.9.99/gnu_610/profiling  -DCMAKE_CXX_FLAGS=-std=c++11  -DCMAKE_EXE_LINKER_FLAGS=-dynamic  -DHWLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/hwloc/1.11.4/gnu_610  -DHPX_WITH_HWLOC=ON  -DHPX_WITH_MALLOC=JEMALLOC  -DJEMALLOC_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/jemalloc/4.2.1/gnu_610  -DBOOST_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/boost/1.61.0/gnu_610  -DHPX_WITH_TESTS=ON -DHPX_WITH_TESTS_BENCHMARKS=ON  -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF -DHPX_WITH_TESTS_HEADERS=OFF  -DHPX_WITH_TESTS_REGRESSIONS=ON -DHPX_WITH_TESTS_UNIT=ON  -DHPX_WITH_EXAMPLES=ON  -DHPX_WITH_PARCELPORT_MPI=ON -DHPX_WITH_PARCELPORT_MPI_MULTITHREADED=ON  -DHPX_WITH_PAPI=OFF  -DHPX_WITH_APEX=OFF -DAPEX_WITH_PAPI=OFF  -DAPEX_WITH_OTF2=OFF   -DOTF2_ROOT=/gpfs/homeb/pcp0/pcp0010/apps/otf2/2.0/gnu_610  -DHPX_WITH_THREAD_IDLE_RATES=ON -DSUBPROJECT_vtkmtest:BOOL=OFF -DSUBPROJECT_spin_glass_solver:BOOL=OFF -DSUBPROJECT_hpxsplat:BOOL=OFF -DSUBPROJECT_VTKm:BOOL=OFF -DSUBPROJECT_HPX_sort:BOOL=OFF -DSUBPROJECT_HPX_linalg:BOOL=OFF -DSUBPROJECT_Blaze:BOOL=OFF -DHPX_WITH_DATAPAR_VC=ON -DOCTOTIGER_WITH_SILO:BOOL=OFF /gpfs/homeb/pcp0/pcp0010/src/greina-hvtkm/
```