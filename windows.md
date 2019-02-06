# Windows
### Boost
```
# cxxflags="-DBOOST_PROGRAM_OPTIONS_DYN_LINK=1"

.\bootstrap.bat
b2 --prefix=c:\Boost\1_68_0 cxxflags="-DBOOST_PROGRAM_OPTIONS_DYN_LINK=1" link=shared variant=release,debug architecture=x86 address-model=64 threading=multi --without-mpi --without-python --without-graph --without-graph_parallel install
```
### HPX
```
 -DHPX_WITH_BOOST_ALL_DYNAMIC_LINK=On
```

### pv-bbp
```
 -DBOOST_ROOT=C:/Boost/1_59_0_vs14 
 -DBoost_INCLUDE_DIR=C:/Boost/1_59_0_vs14/include/boost-1_59
 -DSUBPROJECT_vmmlib:BOOL=ON
 -DSUBPROJECT_Servus:BOOL=ON
 -DSUBPROJECT_Lunchbox:BOOL=ON
 -DSUBPROJECT_BBPSDK:BOOL=ON
 -DSUBPROJECT_BBPTestData:BOOL=ON
 -DSUBPROJECT_Brion:BOOL=ON
 -DSUBPROJECT_pv_zoltan:BOOL=ON
 -DSUBPROJECT_pv_bbp:BOOL=ON
 -Dpv_zoltan_SKIP_FIND:BOOL=ON
 -DPV_ZOLTAN_USE_ZOLTAN_1:BOOL=ON