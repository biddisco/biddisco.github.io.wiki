# Greina

### compiler module doesn't set these, so CMake chokes
```
export CC=/cm/shared/apps/gcc/4.8.4/bin/gcc
export CXX=/cm/shared/apps/gcc/4.8.4/bin/g++
```

### hvtkm
```
cmake -DHPX_WITH_NATIVE_TLS=ON -DHPX_WITH_MALLOC=jemalloc -DJEMALLOC_ROOT=/users/biddisco/apps/jemalloc-4.0.3/ -DBOOST_ROOT=/users/biddisco/apps/boost-1_57_0 -DBoost_COMPILER=-gcc48 -DBoost_LIB_PREFIX:CACHE:STRING=lib -DBoost_DEBUG=OFF -DHWLOC_ROOT=/users/biddisco/apps/hwloc-1.10.1 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF -DCMAKE_CXX_FLAGS="-std=c++11" ~/src/hvtkm/
```