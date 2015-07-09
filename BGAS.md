## BGAS

### boost (gcc)
```
./bootstrap.sh --with-toolset=gcc --prefix=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_55_0
./b2 cxxflags="-std=c++11" --prefix=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0 --layout=versioned architecture=power threading=multi link=shared variant=release address-model=64 -j12 install
```

### hwloc
```
cd ../hwloc-1.8.1
make distclean
./configure \
  --host=powerpc64-bgq-linux \
  --prefix=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/hwloc-1.8.1 \
  --disable-shared \
  --enable-static
#  CPPFLAGS='-I/bgsys/drivers/ppcfloor -I/bgsys/drivers/ppcfloor/spi/include/kernel/cnk/'
make install
```

### hpx
```
cmake \
-DCMAKE_CXX_FLAGS=-std=c++11 \
-DCMAKE_BUILD_TYPE=Release \
-DHPX_WITH_GENERIC_CONTEXT_COROUTINES:BOOL=OFF \
-DHPX_WITH_MALLOC=JEMALLOC \
-DJEMALLOC_INCLUDE_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/jemalloc/include \
-DJEMALLOC_LIBRARY:FILEPATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/jemalloc/lib/libjemalloc.so \
-DBoost_USE_STATIC_LIBS:BOOL=ON \
-DBOOST_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0 \
-DBOOST_INCLUDEDIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0/include/boost-1_56 \
-DBOOST_LIBRARYDIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0/lib \
-DBoost_NO_SYSTEM_PATHS=ON \
-DBoost_COMPILER=-gcc48 \
-DHWLOC_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/hwloc-1.8.1 \
-DHPX_WITH_PARCELPORT_VERBS:BOOL=ON \
-DHPX_PARCELPORT_VERBS_DEVICE:STRING=roq \
-DHPX_PARCELPORT_VERBS_IFNAME:STRING=ib0 \
-DHPX_PARCELPORT_VERBS_INTERFACE:STRING=roq0 \
-DHPX_PARCELPORT_VERBS_MAX_MEMORY_CHUNKS:STRING=100 \
-DHPX_PARCELPORT_VERBS_MEMORY_CHUNK_SIZE:STRING=4096 \
-DHPX_PARCELPORT_VERBS_MESSAGE_PAYLOAD:STRING=512 \
-DRDMAHELPER_WITH_LOGGING:BOOL=OFF \
-DHPX_WITH_THREAD_IDLE_RATES:BOOL=ON \
-DBoost_DEBUG=ON ~/src/hpx
```

###spin glass
```
cmake -DCMAKE_CXX_FLAGS="-std=c++11"
-DHPX_DIR=~/gcc/bgas/build/hpx/lib/cmake/hpx/
-DJEMALLOC_INCLUDE_DIR:PATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/jemalloc/include
-DJEMALLOC_LIBRARY:FILEPATH=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/jemalloc/lib/libjemalloc.so
-DBOOST_ROOT=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0
-DBOOST_INCLUDEDIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0/include/boost-1_56/
-DBOOST_LIBRARYDIR=/gpfs/bbp.cscs.ch/home/biddisco/apps/gcc-4.8.2/boost_1_56_0/lib
-DBoost_NO_SYSTEM_PATHS=ON -DBoost_COMPILER=-gcc48 -DBoost_DEBUG=ON
~/src/spin_glass_solver/
```