# Prerequisites
```
module load slurm
module load git
module load cmake
module load boost/1.54.0-bgqpatch
module load clang/r264510-20160326
module load compat-openmpi-ppc64

export CC=/gpfs/bbp.cscs.ch/apps/bgq/external/bgclang/clang/r264510-20160326/current/bin/bgclang
export CXX=/gpfs/bbp.cscs.ch/apps/bgq/external/bgclang/clang/r264510-20160326/current/bin/bgclang++11
export CXXFLAGS="-std=c++11 -fPIC"
alias clang=/gpfs/bbp.cscs.ch/apps/bgq/external/bgclang/clang/r264510-20160326/current/bin/bgclang++11

export BOOST_VER=1.63.0
export BOOST_ROOT=$HOME/apps/boost/$BOOST_VER
```
# Boost
```
./bootstrap --with-toolset=clang
./b2 toolset=clang cxxflags="-mcpu=a2 -std=c++11 -stdlib=libc++ -D__bgq__ -D-DBOOST_NO_FENV_H -DBOOST_ALL_NO_LIB=1 -I/gpfs/bbp.cscs.ch/apps/bgq/external/bgclang/clang/r264510-20160326/current/libc++/include/c++/v1" --prefix=$BOOST_ROOT --layout=versioned architecture=power threading=multi link=shared variant=debug,release -j12 install
```
# cpptest
```
cmake \
 -DBOOST_LIBRARYDIR=$HOME/apps/boost/1.63.0/lib/ \
 -DBOOST_ROOT=$BOOST_ROOT \
 -DBoost_COMPILER=-clang39 \
 ~/src/cpptest
```
