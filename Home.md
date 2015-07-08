### Mac OSX compilation
## hvtkm HPX+VTKM
```
cmake
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_CXX_FLAGS=-std=c++11 \
 -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hvtkm \
 -DHPX_WITH_PARCELPORT_MPI=OFF \
 -DHPX_WITH_PARCELPORT_TCP=ON \
 -DHPX_WITH_TESTS:BOOL=OFF 
 -DHPX_WITH_EXAMPLES:BOOL=OFF \
 -DHWLOC_ROOT:PATH=/Users/biddisco/apps/hwloc-1.9.1 \
 -DHWLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/hwloc-1.9.1/include \
 -DHWLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/hwloc-1.9.1/lib/libhwloc.dylib \
 -DHPX_BUILD_TESTS_EXTERNAL_BUILD=OFF \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_57_0 \
 -DBoost_COMPILER=-xgcc42 \
 -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF \
 -DCUDA_NVCC_FLAGS:STRING="-gencode=arch=compute_20,code=compute_20;-std=c++11;-D_HAS_CPP0X" \
 -DVTKm_ENABLE_CUDA:BOOL=ON \
 -DVTKm_ENABLE_HPX:BOOL=ON \
 ~/src/hvtkm
```