# Ault settings
## prerequisites
```
GCC_version=8.3.0
CMAKE_version=3.15.0

# Install location
INSTALL_ROOT=$HOME/apps/gcc/$GCC_version

# Versions
HWLOC_VER=2.0.3
JEMALLOC_VER=5.1.0
OTF2_VER=2.1.1
BOOST_VER=1.68.0
BOOST_SUFFIX=1_68_0
BOOST_ROOT=$INSTALL_ROOT/boost/$BOOST_VER
PAPI_VER=5.5.1

# Modules
module load   gcc/$GCC_version
module load   CMake/$CMAKE_version

#
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC
#
export CFLAGS=-fPIC
export CXXFLAGS="-fPIC -march=native -mtune=native -ffast-math -std=c++17 -fno-omit-frame-pointer"
export LDFLAGS="-dynamic"
export LDCXXFLAGS="$LDFLAGS -std=c++17 -latomic"

# Apex output
export APEX_OTF2=1
export APEX_PROFILE=1
export APEX_SCREEN_OUTPUT=1

# defaults for JB
export SRC=$HOME/src/
export BLD=$HOME/build/

# Aliases
alias cds='cd $SCRATCH'
alias cdc='cd $SRC'
alias cdb='cd $BLD'

```

### #Boost
```
cdb
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="$CXXFLAGS" --prefix=$BOOST_ROOT --layout=versioned threading=multi link=shared variant=debug,release address-model=64 --without-mpi --without-python --without-graph --without-graph_parallel -j8 install
```
