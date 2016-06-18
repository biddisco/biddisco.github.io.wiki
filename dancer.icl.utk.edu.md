### Settings/Options
When random segmentation faults occur, it may be caused by stack overflow on HPX threads, try setting this with increasing values to see if the random fault goes away
```
-Ihpx.stacks.small_size=0x10000
```

### Setup 
Assumes `${HOME}==/home/haidar`

### GCC
```
module load module load gcc/5.3.0
```

### HWLoc 
```
cd ${HOME}/cscs
wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.3.tar.gz
tar -xzf hwloc-1.11.3.tar.gz
cd hwloc-1.11.3
./configure --prefix=${HOME}/cscs/install/hwloc-1.11.3
make -j8 install
```

### jemalloc
```
cd ${HOME}/cscs
wget https://github.com/jemalloc/jemalloc/releases/download/4.2.1/jemalloc-4.2.1.tar.bz2
tar -xjf jemalloc-4.2.1.tar.bz2
cd jemalloc-4.2.1
./configure --prefix=${HOME}/cscs/install/jemalloc-4.2.1
make -j8 install
```

### Boost : ONLY use version 1.59
```
cd ${HOME}/cscs
wget http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz
tar -xzf boost_1_59_0.tar.gz
cd boost_1_59_0
./bootstrap.sh --prefix=${HOME}/cscs/install/boost-1_59_0
./b2 cxxflags="-std=c++11" --prefix=${HOME}/cscs/install/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

### HPX (latest master branch)
```
cd ${HOME}/cscs
git clone https://github.com/STEllAR-GROUP/hpx.git
mkdir hpxbuild
cd hpxbuild
cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_FLAGS=-std=c++11 \
  -DCMAKE_EXE_LINKER_FLAGS=-dynamic \
  -DCMAKE_INSTALL_PREFIX=${HOME}/cscs/install/hpx \
  -DHPX_WITH_MALLOC=JEMALLOC \
  -DJEMALLOC_INCLUDE_DIR:PATH=${HOME}/cscs/install/jemalloc-4.2.1/include \
  -DJEMALLOC_LIBRARY:FILEPATH=${HOME}/cscs/install/jemalloc-4.2.1/lib/libjemalloc.so \
  -DBOOST_ROOT=${HOME}/cscs/install/boost-1_59_0 \
  -DBoost_INCLUDE_DIR=${HOME}/cscs/install/boost-1_59_0/include/boost-1_59 \
  -DBoost_LIBRARY_DIR=${HOME}/cscs/install/boost-1_59_0/lib \
  -DHPX_WITH_TESTS:BOOL=ON \
  -DHPX_WITH_TESTS_BENCHMARKS=OFF \
  -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
  -DHPX_WITH_TESTS_HEADERS=OFF \
  -DHPX_WITH_TESTS_REGRESSIONS=OFF \
  -DHPX_WITH_EXAMPLES:BOOL=OFF \
  -DHPX_WITH_HWLOC:BOOL=ON \
  -DHWLOC_ROOT=${HOME}/cscs/install/hwloc-1.11.1 \
  -DHPX_WITH_PARCELPORT_MPI:BOOL=ON \
  -DDART_TESTING_TIMEOUT=45 \
   ${HOME}/cscs/hpx

make -j4 install (optional)

make -j4 tests.unit
ctest -R tests.unit
```
Note that building hpx tests can use a lot of memory (because of the heavy use of templates), so using `make -j4` might be better than `make -j8` (or higher) as it reduces memory swapping etc.

### Updating HPX
Do not update master branch if there is a lot of red on this page
http://hermione.cct.lsu.edu/console
Check GCC 5.2 or closest matching compiler to the one you are using.
```
cd ${HOME}/cscs/hpx
git pull origin master

cd ${HOME}/cscs/hpxbuild
make -j4

make -j4 install (optional)
```