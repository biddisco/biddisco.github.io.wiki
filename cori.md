```
export LDFLAGS=-dynamic
export CFLAGS=-fPIC
export CXXFLAGS=-fPIC
export CC=/opt/cray/pe/craype/default/bin/cc
export CXX=/opt/cray/pe/craype/default/bin/CC
```

```
# Versions
HWLOC_VER=1.11.5
JEMALLOC_VER=4.5.0
BOOST_VER=1.63.0
BOOST_MAJOR=1_63
BOOST_SUFFIX=1_63_0
export BOOST_ROOT=$HOME/apps/daint/boost/$BOOST_VER/gnu_620
PREFIX=$HOME/apps/boost/$BOOST_VER
```

### #hwloc
```
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --prefix=/apps/hwloc/$HWLOC_VER
make -j8 install
```

### #jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh --prefix=/apps/jemalloc/$JEMALLOC_VER
make -j8 -k install
```

### #Boost
```
wget http://vorboss.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="-std=c++11" --prefix=$BOOST_ROOT --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

```
cmake -DCMAKE_BUILD_TYPE=Debug -DHPX_WITH_PARCELPORT_LIBFABRIC=ON -DHPX_PARCELPORT_LIBFABRIC_LOGGING=ON -DHPX_WITH_MALLOC=JEMALLOC -D