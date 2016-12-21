# Mac OSX
### Utility commands
Fetch the subproject settings and make them into a cmake string
```
grep SUBPROJECT CMakeCache.txt | sed 's/^/ -D/g' | sed 's/$/ \\/g'
```
### Boost (XCode 8)
```
 wget http://vorboss.dl.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.gz
tar -xzf boost_1_59_0.tar.gz
cd boost_1_59_0
./bootstrap.sh --prefix=/Users/biddisco/apps/boost/1.59.0
./b2 cxxflags="-std=c++14" --prefix=/Users/biddisco/apps/boost/1.59.0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### hwloc (XCode 8)
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.4.tar.gz

# untar
tar -xzf hwloc-1.11.4.tar.gz

# configure and install
cd hwloc-1.11.4
./configure --prefix=/Users/biddisco/apps/hwloc/1.11.4
make -j8 install
```
### jemalloc (XCode 8)
```
tar -xjf ~/Downloads/jemalloc-4.2.1.tar.bz2
cd jemalloc-4.2.1/
./configure --prefix=/Users/biddisco/apps/jemalloc/4.2.1
```
## HPX (XCode 8)
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_CXX_FLAGS=-std=c++14 \
 -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/tutorial \
 -DHPX_WITH_NATIVE_TLS=ON \
 -DHPX_WITH_PARCELPORT_MPI=ON \
 -DHPX_WITH_PARCELPORT_TCP=ON \
 -DHPX_WITH_THREAD_IDLE_RATES=ON \
 -DHPX_WITH_TESTS=ON \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_EXAMPLES=ON \
 -DBOOST_ROOT=/Users/biddisco/apps/boost/1.59.0 \
 -DBoost_COMPILER=-xgcc42 \
 -DHWLOC_ROOT:PATH=/Users/biddisco/apps/hwloc/1.11.4 \
 -DHWLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/hwloc/1.11.4/include \
 -DHWLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/hwloc/1.11.4/lib/libhwloc.dylib \
 -DHPX_WITH_MALLOC=JEMALLOC \
 -DJEMALLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/jemalloc/4.2.1/include \
 -DJEMALLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/jemalloc/4.2.1/lib/libjemalloc.dylib \
 -DHPX_DOWNLOAD_AS_SUBPROJECT=ON \
 -DSUBPROJECT_HPX=ON \
 ~/src/tutorials/examples
```
HVTKM
```
 -DSUBPROJECT_VTKm:BOOL=OFF \
 -DSUBPROJECT_HPX_linalg:BOOL=ON \
 -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF \
 -DCUDA_NVCC_FLAGS:STRING="-gencode=arch=compute_20,code=compute_20;-std=c++11;-D_HAS_CPP0X" \
 -DVTKm_ENABLE_CUDA:BOOL=ON \
 -DVTKm_ENABLE_HPX:BOOL=ON \

make -j8 examples tests
```
### SuperNest(mc)
```
cmake \
 -DMKL_ROOT=/opt/intel//composer_xe_2013_sp1.1.103/mkl \
 -DBOOST_ROOT=/Users/biddisco/apps/boost/1.59.0 \
 -DBoost_COMPILER=-xgcc42 \
 -DHPX_WITH_EXAMPLES=OFF \
 -DHPX_WITH_TESTS=OFF \
 -DHDF5_DIR=/Users/biddisco/apps/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DFFTW_INCLUDE_DIR=/usr/local/Cellar/fftw/3.3.5/include/ \
 -DFFTW_LIBRARY=/usr/local/Cellar/fftw/3.3.5/lib/libfftw3.a \
 ~/src/supernest/
```

# Older stuff below here, use with caution

### Boost XCode previous
```
./bootstrap.sh --prefix=/Users/biddisco/apps/boost-1_59_0 --with-python=python3.4
./b2 cxxflags="-std=c++14 -fsanitize=address" linkflags="-fsanitize=address" --prefix=/Users/biddisco/apps/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
Then to build python support
```
./b2 --with-python include=/usr/local/Cellar/python3/3.4.2_1/Frameworks/Python.framework/Versions/3.4/include/python3.4m/  cxxflags="-std=c++11" --prefix=/Users/biddisco/apps/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```
### HWLoc
```
./configure --prefix=/Users/biddisco/apps/hwloc-1.10.1
make -j8 install
```

### HDF5-1.10.0
```
cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hdf5-1.10.0 \
 -DHDF5_BUILD_TOOLS:BOOL=ON \
 -DHDF5_BUILD_EXAMPLES:BOOL=OFF \
 -DHDF5_BUILD_CPP_LIB:BOOL=OFF \
 -DHDF5_BUILD_HL_LIB:BOOL=ON \
 -DHDF5_ENABLE_PARALLEL:BOOL=ON \

```
### hpx
```
cmake \
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hpx \
 -DHWLOC_ROOT=/Users/biddisco/apps/hwloc-1.10.1 \
 -DHWLOC_INCLUDE_DIR=/Users/biddisco/apps/hwloc-1.10.1/lib/libhwloc.dylib \
 -DHWLOC_LIBRARY=/Users/biddisco/apps/hwloc-1.10.1/lib/libhwloc.dylib \
 -DHPX_WITH_PARCELPORT_MPI=ON \
 -DHPX_WITH_PARCELPORT_TCP=OFF \
 -DHPX_BUILD_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_EXAMPLES=OFF \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0 \
 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_59_0/lib \
 -DBoost_COMPILER=-xgcc42 \
 ~/src/hpx
```

### spin-glass
```
cmake \
 -DCMAKE_BUILD_TYPE=Debug \
 -DHWLOC_ROOT=~/apps/hwloc-1.9.1/ \
 -DHWLOC_INCLUDE_DIR=~/apps/hwloc-1.9.1/lib/libhwloc.dylib \
 -DHWLOC_LIBRARY=~/apps/hwloc-1.9.1/lib/libhwloc.dylib \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_57_0 \
 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_57_0/include/boost-1_57 \
 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_57_0/lib \
 -DBoost_COMPILER=-xgcc42 \
 -DHPX_DIR=/Users/biddisco/build/hpx/lib/cmake/hpx \
 ~/src/spin_glass_solver
```

### Spin glass master project
```
cmake \
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_CXX_FLAGS="-std=c++11" \
 -DHWLOC_ROOT=/Users/biddisco/apps/hwloc-1.9.1 \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_57_0 \
 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_57_0/include/boost-1_57 \
 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_57_0/lib \
 -DBoost_COMPILER=-xgcc42 \
 -Dspin_glass_solver_SKIP_FIND=ON 
 ~/src/spin_master
```

### ParaView 4
```
cmake 
 -DMPI_ROOT:STRING=/Users/biddisco/apps/mpich-3.1 \
 -DMPI_DIR:STRING=/Users/biddisco/apps/mpich-3.1 \
 -DMPI_C_INCLUDE_PATH:STRING=/Users/biddisco/apps/mpich-3.1/include \
 -DMPI_C_LIBRARIES:STRING=/Users/biddisco/apps/mpich-3.1/lib/libmpich.dylib \
 -DMPI_EXTRA_LIBRARY:STRING="/Users/biddisco/apps/mpich-3.1/lib/libmpi.dylib;/Users/biddisco/apps/mpich-3.1/lib/libmpl.dylib;/Users/biddisco/apps/mpich-3.1/lib/libopa.dylib" \
 -DMPI_CXX_INCLUDE_PATH:STRING=/Users/biddisco/apps/mpich-3.1/include \
 -DMPI_CXX_LIBRARIES:STRING="/Users/biddisco/apps/mpich-3.1/lib/libmpichcxx.dylib;/Users/biddisco/apps/mpich-3.1/lib/libpmpi.dylib" \
 -DMPI_C_COMPILER:STRING=/Users/biddisco/apps/mpich-3.1/bin/mpi-g++ \
 -DMPI_FOUND:BOOL=On \
 ~/src/paraview

cmake -DCMAKE_BUILD_TYPE=Release BUILD_TESTING:BOOL=OFF -DPARAVIEW_USE_MPI:BOOL=ON -DCMAKE_PREFIX_PATH:STRING=/usr/local/Cellar/qt5/5.4.0/ -DBUILD_TESTING:BOOL=OFF -DPARAVIEW_QT_VERSION:STRING=5 ~/src/paraview

ccmake -DCMAKE_BUILD_TYPE=Release BUILD_TESTING:BOOL=OFF -DPARAVIEW_USE_MPI:BOOL=ON -DCMAKE_PREFIX_PATH:STRING=/usr/local/Cellar/qt5/5.4.0/ -DBUILD_TESTING:BOOL=OFF -DPARAVIEW_QT_VERSION:STRING=5 -DVTK_USE_SYSTEM_HDF5:BOOL=ON -DHDF5_DIR=~/apps/hdf5_1_8_cmake/share/cmake/hdf5  ~/src/paraview
```
### ParaView 5
```
grep "PARAVIEW_BUILD_PLUGIN[^-]*:" CMakeCache.txt | sed 's/^/ -D/g' | sed 's/$/ \\/g' | sed 's/FALSE/OFF/g' | sed 's/TRUE/OFF/g'

cmake \
 -G Ninja \
 -DPARAVIEW_QT_VERSION:STRING=5 \
 -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.5.1_2 \
 -DQt5_DIR=/usr/local/Cellar/qt5/5.5.1_2/lib/cmake/Qt5 \
 -DQT_HELP_GENERATOR:FILEPATH=/usr/local/Cellar/qt5/5.5.1_2/bin/qhelpgenerator \
 -DQT_XMLPATTERNS_EXECUTABLE:FILEPATH=/usr/local/Cellar/qt5/5.5.1_2/bin/xmlpatterns \
 -DPARAVIEW_USE_MPI:BOOL=ON \
 -DBUILD_TESTING:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_AcceleratedAlgorithms:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_AdiosReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_AnalyzeNIfTIIO:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ArrowGlyph:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_CDIReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_EyeDomeLighting:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ForceTime:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_GMVReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_GeodesicMeasurement:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_H5PartReader:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_InSituExodus:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_MantaView:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_MobileRemoteControl:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_Moments:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_NonOrthogonalSource:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_PacMan:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_PointSprite:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_RGBZView:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SLACTools:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SciberQuestToolKit:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SierraPlotTools:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_StreamingParticles:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_SurfaceLIC:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_ThickenLayeredCells:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_UncertaintyRendering:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_VRPlugin:BOOL=OFF \
 -DPARAVIEW_BUILD_PLUGIN_VaporPlugin:BOOL=OFF \
~/src/paraview
```
### bbp-pv

Fixing various python generation problems
```
python /Users/biddisco/src/bbp-pv/ZeroBuf/zerobuf/share/zerobuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/bbp/ZeroBuf/include/zerobuf/render /Users/biddisco/src/bbp-pv/ZeroBuf/zerobuf/render/camera.fbs
python /Users/biddisco/src/bbp-pv/ZeroBuf/zerobuf/share/zerobuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/bbp/ZeroBuf/tests /Users/biddisco/src/bbp-pv/ZeroBuf/tests/testSchema.fbs
python /Users/biddisco/build/bbp/ZeroBuf/share/ZeroBuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/bbp/zeq/tests /Users/biddisco/src/bbp-pv/zeq/tests/../zeq/detail/echo.fbs
```
Madrid folder version
```
python /Users/biddisco/src/madrid/ZeroBuf/zerobuf/share/zerobuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/madrid/ZeroBuf/include/zerobuf/render /Users/biddisco/src/madrid/ZeroBuf/zerobuf/render/camera.fbs
python /Users/biddisco/src/madrid/ZeroBuf/zerobuf/share/zerobuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/madrid/ZeroBuf/tests /Users/biddisco/src/madrid/ZeroBuf/tests/testSchema.fbs
python /Users/biddisco/build/madrid/ZeroBuf/share/ZeroBuf/CMake/../../../bin/zerobufCxx.py -o /Users/biddisco/build/madrid/zeq/tests /Users/biddisco/src/madrid/zeq/tests/../zeq/detail/echo.fbs
```
Sept 2015
```
xcmake -DCMAKE_PREFIX_PATH:STRING=/usr/local/Cellar/qt5/5.4.0 -DCMAKE_CXX_FLAGS="-std=c++11"  -DBOOST_ROOT=/Users/biddisco/apps/boost-1_57_0/  -DBoost_COMPILER=-xgcc42  -DBUILDYARD_DISABLED=ON  -DCOMMON_LIBRARY_TYPE:STRING=SHARED  -DCMAKE_OSX_ARCHITECTURES=x86_64  -DParaView_DIR=~/build/pv4  -DHDF5_DIR=~/apps/hdf5_1_8_cmake/share/cmake/hdf5  -DH5FDdsm_DIR=/Users/biddisco/apps/h5fddsm/share/cmake/h5fddsm/  -DFLATBUFFERS_USE_CXX03_STDLIB=ON  -DPV_CUDA_PISTON_USE_BOOST_TUPLE=OFF  -DCUDA_NVCC_FLAGS="-gencode=arch=compute_20,code=compute_20 -std=c++11 -D_HAS_CPP0X"  -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF  -DSUBPROJECT_BBPSDK:BOOL=ON  -DSUBPROJECT_BBPTestData:BOOL=ON  -DSUBPROJECT_Brion:BOOL=ON  -DSUBPROJECT_Collage:BOOL=OFF  -DSUBPROJECT_Deflect:BOOL=OFF  -DSUBPROJECT_Equalizer:BOOL=OFF  -DSUBPROJECT_Fivox:BOOL=ON  -DSUBPROJECT_FlatBuffers:BOOL=ON  -DSUBPROJECT_GLStats:BOOL=OFF  -DSUBPROJECT_ITK:BOOL=ON  -DSUBPROJECT_Livre:BOOL=OFF  -DSUBPROJECT_Lunchbox:BOOL=ON  -DSUBPROJECT_Monsteer:BOOL=ON  -DSUBPROJECT_Pression:BOOL=OFF  -DSUBPROJECT_RESTBridge:BOOL=OFF  -DSUBPROJECT_Servus:BOOL=ON  -DSUBPROJECT_ZeroBuf:BOOL=ON  -DSUBPROJECT_codash:BOOL=OFF  -DSUBPROJECT_cppnetlib:BOOL=OFF  -DSUBPROJECT_dash:BOOL=OFF  -DSUBPROJECT_hwsd:BOOL=OFF  -DSUBPROJECT_neuroschem:BOOL=ON  -DSUBPROJECT_nore:BOOL=ON  -DSUBPROJECT_nsol:BOOL=ON  -DSUBPROJECT_pv_MIP:BOOL=OFF  -DSUBPROJECT_pv_astro:BOOL=OFF  -DSUBPROJECT_pv_bbp:BOOL=ON  -DSUBPROJECT_pv_cuda_piston:BOOL=OFF  -DSUBPROJECT_pv_meshless:BOOL=OFF  -DSUBPROJECT_pv_splotch:BOOL=OFF  -DSUBPROJECT_pv_temporal:BOOL=OFF  -DSUBPROJECT_pv_zeq:BOOL=ON  -DSUBPROJECT_pv_zoltan:BOOL=ON  -DSUBPROJECT_vmmlib:BOOL=ON  -DSUBPROJECT_zeq:BOOL=ON -DBUILD_EXAMPLES:BOOL=OFF ~/src/madrid
```
## 2-Madrid
```
cmake -DCMAKE_CXX_FLAGS="-std=c++11" -DCMAKE_OSX_ARCHITECTURES=x86_64 -DHDF5_DIR=/Users/biddisco/apps/hdf5_1_8_cmake/share/cmake/hdf5 -DH5FDdsm_DIR=/Users/biddisco/apps/h5fddsm/share/cmake/h5fddsm -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0  -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59/  -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_59_0/lib  -DBoost_COMPILER=-xgcc42 -DCUDA_NVCC_FLAGS="-gencode=arch=compute_20,code=compute_20 -std=c++11 -D_HAS_CPP0X" -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.4.0/ -DParaView_DIR=/Users/biddisco/build/pv4 ~/src/madrid/
```
```
# splotch needs -D_HAS_CPP0X for cuda compilation
cmake \
 -DCMAKE_CXX_FLAGS="-std=c++11" \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_57_0/ \
 -DBoost_COMPILER=-xgcc42 \
 -DBUILDYARD_DISABLED=ON \
 -DCOMMON_LIBRARY_TYPE:STRING=STATIC \
 -DCMAKE_OSX_ARCHITECTURES=x86_64 \
 -DParaView_DIR=~/build/pv4 \
 -DHDF5_DIR=~/apps/hdf5_1_8_cmake/share/cmake/hdf5 \
 -DH5FDdsm_DIR=/Users/biddisco/apps/h5fddsm/share/cmake/h5fddsm/ \
 -DFLATBUFFERS_USE_CXX03_STDLIB=ON \
 -DPV_CUDA_PISTON_USE_BOOST_TUPLE=OFF \
 -DCUDA_NVCC_FLAGS="-gencode=arch=compute_20,code=compute_20 -std=c++11 -D_HAS_CPP0X" \
 -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF \
 -DICARUS_NO_LIBCXX:BOOL=ON \
 -DICARUS_USE_H5FDDSM:BOOL=ON \
 -DICARUS_USE_H5PART:BOOL=OFF \
 -DICARUS_USE_NETCDF:BOOL=OFF \
 -DSUBPROJECT_Collage:BOOL=OFF \
 -DSUBPROJECT_codash:BOOL=OFF \
 -DSUBPROJECT_pv_splotch:BOOL=OFF \
 ~/src/bbp-pv
```

## hvtkm HPX+VTKM
```
cmake \
 -DCMAKE_BUILD_TYPE=Debug \
 -DCMAKE_CXX_FLAGS=-std=c++14 \
 -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hvtkm \
 -DHPX_WITH_PARCELPORT_MPI=OFF \
 -DHPX_WITH_PARCELPORT_TCP=ON \
 -DHPX_WITH_TESTS:BOOL=OFF \
 -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF \
 -DHPX_WITH_EXAMPLES:BOOL=OFF \
 -DHWLOC_ROOT:PATH=/Users/biddisco/apps/hwloc-1.11.2 \
 -DHWLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/hwloc-1.11.2/include \
 -DHWLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/hwloc-1.11.2/lib/libhwloc.dylib \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_61_0 \
 -DBoost_COMPILER=-xgcc42 \
 -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF \
 -DCUDA_NVCC_FLAGS:STRING="-gencode=arch=compute_20,code=compute_20;-std=c++11;-D_HAS_CPP0X" \
 -DVTKm_ENABLE_CUDA:BOOL=ON \
 -DVTKm_ENABLE_HPX:BOOL=ON \
 ~/src/hvtkm

cmake  -DCMAKE_BUILD_TYPE=Debug  -DCMAKE_CXX_FLAGS=-std=c++14  -DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hvtkm  -DHPX_WITH_PARCELPORT_MPI=OFF  -DHPX_WITH_PARCELPORT_TCP=ON  -DHPX_WITH_TESTS:BOOL=OFF  -DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF  -DHPX_WITH_EXAMPLES:BOOL=OFF  -DHWLOC_ROOT:PATH=/Users/biddisco/apps/hwloc-1.11.2  -DHWLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/hwloc-1.11.2/include  -DHWLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/hwloc-1.11.2/lib/libhwloc.dylib  -DBOOST_ROOT=/Users/biddisco/apps/boost-1_61_0  -DBoost_COMPILER=-xgcc42  -DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF  -DCUDA_NVCC_FLAGS:STRING="-gencode=arch=compute_20,code=compute_20;-std=c++11;-D_HAS_CPP0X"  -DVTKm_ENABLE_CUDA:BOOL=ON  -DVTKm_ENABLE_HPX:BOOL=ON  ~/src/hvtkm

```
In CLion + ParaView for HPXsplatter
```
-DCMAKE_CXX_FLAGS=-std=c++11
-DCMAKE_INSTALL_PREFIX=/Users/biddisco/apps/hvtkm
-DHPX_WITH_PARCELPORT_MPI=OFF
-DHPX_WITH_PARCELPORT_TCP=ON
-DHPX_WITH_TESTS:BOOL=ON
-DHPX_WITH_TESTS_EXTERNAL_BUILD=OFF
-DHPX_WITH_EXAMPLES:BOOL=OFF
-DHWLOC_ROOT:PATH=/Users/biddisco/apps/hwloc-1.10.1
-DHWLOC_INCLUDE_DIR:PATH=/Users/biddisco/apps/hwloc-1.10.1/include
-DHWLOC_LIBRARY:FILEPATH=/Users/biddisco/apps/hwloc-1.10.1/lib/libhwloc.dylib
-DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0
-DBoost_COMPILER=-xgcc42
-DCUDA_PROPAGATE_HOST_FLAGS:BOOL=OFF
-DCUDA_NVCC_FLAGS:STRING=-gencode=arch=compute_20,code=compute_20;-std=c++11;-D_HAS_CPP0X
-DVTKm_ENABLE_CUDA:BOOL=ON
-DVTKm_ENABLE_HPX:BOOL=ON
-DHPX_WITH_TOOLS:BOOL=ON
-DParaView_DIR:PATH=/Users/biddisco/build/pv4
-DCMAKE_PREFIX_PATH:STRING=/usr/local/Cellar/qt5/5.4.0
```

### Trilinos
```
cmake \
 -DTrilinos_ASSERT_MISSING_PACKAGES=OFF \
 -DBUILD_TESTING:BOOL=OFF \
 -DTrilinos_ENABLE_Zoltan2:BOOL=ON \
 -DTrilinos_ENABLE_Fortran:BOOL=OFF \
 -DTPL_ENABLE_MPI:BOOL=ON \
 -DTrilinos_ENABLE_ALL_OPTIONAL_PACKAGES=OFF \
 ~/src/trilinos
```
### pv-zoltan (pv5)
```
cmake \
 -DParaView_DIR=~/build/pv5 \
 -DMPIEXEC_MAX_NUMPROCS:STRING=4 \
 -DQt5_DIR=/usr/local/Cellar/qt5/5.4.0/lib/cmake/Qt5 \
 -DQT_HELP_GENERATOR:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/qhelpgenerator \
 -DQT_XMLPATTERNS_EXECUTABLE:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/xmlpatterns \
 -DDART_TESTING_TIMEOUT=20 \
 ~/src/pv-zoltan/
```
### Ravel (+muster)
```
wget http://tu-dresden.de/die_tu_dresden/zentrale_einrichtungen/zih/forschung/projekte/otf/dateien/OTF-1.12.5salmon.tar.gz
./configure --prefix=/Users/biddisco/apps/otf-1.12.5
```
```
wget http://www.vi-hps.org/upload/packages/otf2/otf2-1.5.1.tar.gz
./configure --prefix=/Users/biddisco/apps/otf2-1.5.1
```
```
ccmake \
 -DQt5_DIR=/usr/local/Cellar/qt5/5.4.0/lib/cmake/Qt5 \
 -DQT_HELP_GENERATOR:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/qhelpgenerator \
 -DQT_XMLPATTERNS_EXECUTABLE:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/xmlpatterns \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0 \
 -DBoost_COMPILER=-xgcc42 \
 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_59_0/lib \
 -DCMAKE_PREFIX_PATH="/Users/biddisco/apps/otf-1.12.5/;/Users/biddisco/apps/otf2-1.5.1/" 
 ~/src/ravel/
```
### egpgv project
```
cmake -G"Eclipse CDT4 - Ninja" -DParaView_DIR=~/build/pv5 -DCMAKE_CXX_FLAGS=-std=c++11 -DCMAKE_C_FLAGS=-fPIC  -DMPIEXEC_MAX_NUMPROCS:STRING=4  -DQt5_DIR=/usr/local/Cellar/qt5/5.4.0/lib/cmake/Qt5  -DQT_HELP_GENERATOR:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/qhelpgenerator  -DQT_XMLPATTERNS_EXECUTABLE:FILEPATH=/usr/local/Cellar/qt5/5.4.0/bin/xmlpatterns  -DDART_TESTING_TIMEOUT=20  -DHDF5_DIR=~/apps/hdf5_1_8_cmake/share/cmake/hdf5/ -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0 -DBoost_COMPILER=-xgcc42 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_59_0/lib ~/src/egpgv/
```

### DCA++
```
cmake -G'Eclipse CDT4 - Ninja' \
 -DNFFT_DIR=~/apps/nfft-3.3.0/ \
 -DSPGLIB_DIR=~/apps/spglib-1.9.0/ \
 -DHDF5_DIR=/Users/biddisco/apps/hdf5_1_8_cmake/share/cmake/hdf5/ \
 -DDCA_TESTS:BOOL=ON \
 -DDCA_TESTS_INCLUDE_ADVANCED:BOOL=ON \
 -Dgtest_DIR=/Users/biddisco/src/dcamaster/dca/libs/gmock-1.7.0/gtest \
 ~/src/dcamaster/dca
```

### DCA++
```
cmake \
 -G'Eclipse CDT4 - Ninja' \
 -DCMAKE_BUILD_TYPE=Debug \
 -DHWLOC_ROOT=~/apps/hwloc-1.11.2/ \
 -DHWLOC_INCLUDE_DIR=~/apps/hwloc-1.11.2/include \
 -DHWLOC_LIBRARY=~/apps/hwloc-1.11.2/lib/libhwloc.dylib \
 -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0 \
 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59 \
 -DBoost_LIBRARY_DIR=/Users/biddisco/apps/boost-1_59_0/lib \
 -DBoost_COMPILER=-xgcc42 \
 -DHPX_WITH_TESTS:BOOL=OFF \
 -DHPX_WITH_EXAMPLES:BOOL=OFF \
 -DHPX_WITH_NATIVE_TLS=ON \
 -DHPX_WITH_MALLOC=jemalloc \
 -DHPXCL_WITH_CUDA:BOOL=ON \
 -DJEMALLOC_ROOT=/Users/biddisco/apps/jemalloc-4.1.0 \
 -DNFFT_DIR=~/apps/nfft-3.3.0/ \
 -DSPGLIB_DIR=~/apps/spglib-1.9.0/ \
 -DHDF5_DIR=/Users/biddisco/apps/hdf5_1_8_cmake/share/cmake/hdf5/ \
 -DDCA_TESTS:BOOL=ON \
 -DDCA_TESTS_INCLUDE_ADVANCED:BOOL=ON \
 -Dgtest_DIR=/Users/biddisco/src/dcamaster/dca/libs/gmock-1.7.0/gtest \
 ~/src/dcamaster/
```
## HPX-splat
```
cmake -DHPX_DIR=~/build/hvtkm/hpx/lib/cmake/HPX -DBoost_DEBUG=ON -DBOOST_ROOT=/Users/biddisco/apps/boost-1_59_0 -DBoost_INCLUDE_DIR=/Users/biddisco/apps/boost-1_59_0/include/boost-1_59  -DParaView_DIR=~/build/pv5 -DCMAKE_PREFIX_PATH:STRING=/usr/local/Cellar/qt5/5.6.0/  ~/src/hpxsplat/
```

## GL problems with CMake
```
CMake Error at /usr/local/Cellar/qt5/5.6.0/lib/cmake/Qt5Gui/Qt5GuiConfigExtras.cmake:9 (message):
  Failed to find "gl.h" in
  "/System/Library/Frameworks/OpenGL.framework/Headers;/System/Library/Frameworks/AGL.framework/Headers".
```
Add
```
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.11.sdk/System/Library/Frameworks/OpenGL.framework/Headers/
```
as
```
set(_GL_INCDIRS "/System/Library/Frameworks/OpenGL.framework/Headers" "/System/Library/Frameworks/AGL.framework/Headers"
"/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.11.sdk/System/Library/Frameworks/OpenGL.framework/Headers")
```
to ```/usr/local/Cellar/qt5/5.6.0/lib/cmake/Qt5Gui/Qt5GuiConfigExtras.cmake```