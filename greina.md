# Greina

### compiler module doesn't set these, so CMake chokes
```
export CC=/cm/shared/apps/gcc/4.8.4/bin/gcc
export CXX=/cm/shared/apps/gcc/4.8.4/bin/g++
```

### hvtkm
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DHPX_WITH_NATIVE_TLS=ON \
 -DHPX_WITH_MALLOC=jemalloc \
 -DJEMALLOC_ROOT=/users/biddisco/apps/jemalloc-4.0.3 \
 -DBOOST_ROOT=/users/biddisco/apps/boost-1_57_0 \
 -DBoost_COMPILER=-gcc48 \
 -DBoost_LIB_PREFIX:CACHE:STRING=lib \
 -DBoost_DEBUG=OFF \
 -DHWLOC_ROOT=/users/biddisco/apps/hwloc-1.10.1 \
 -DHPX_WITH_PARCELPORT_MPI:BOOL=OFF \
 -DCMAKE_CXX_FLAGS="-std=c++11" \
 -DTBB_ROOT=/cm/shared/apps/intel-tbb-oss/intel64/43_20150424oss \
 -DTBB_LIBRARY_DEBUG:FILEPATH=/cm/shared/apps/intel-tbb-oss/intel64/43_20150424oss/lib/gcc4.4/libtbb_debug.so \
 -DTBB_LIBRARY_RELEASE:FILEPATH=/cm/shared/apps/intel-tbb-oss/intel64/43_20150424oss/lib/gcc4.4/libtbb.so \
 ~/src/hvtkm/
```
### FastCodeML
```
cmake -DUSE_HPX:BOOL=ON -DUSE_MPI:BOOL=OFF -DUSE_OPENMP:BOOL=OFF -DINCLUDE_DIR_NLOPT=~/apps/nlopt-2.4.2/include/ -DLINK_DIR_NLOPT=~/apps/nlopt-2.4.2/lib/  -DBOOST_ROOT=/users/biddisco/apps/boost-1_57_0 -DBoost_COMPILER=-gcc48  -DBoost_LIB_PREFIX:CACHE:STRING=lib  -DBoost_DEBUG=OFF -DHPX_IGNORE_COMPILER_COMPATIBILITY=ON -DLINK_DIR_LAPACK=/cm/shared/apps/lapack/gcc/64/3.5.0 -DLINK_DIR_BLAS=/cm/shared/apps/blas/gcc/1/lib64 -DCMAKE_EXE_LINKER_FLAGS="-llapack -lblas" ~/src/fastcodeml/
```