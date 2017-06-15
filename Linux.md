```
export CFLAGS=-fPIC
export CXXFLAGS=-fPIC
```

```
# Versions

INSTALL_ROOT=$HOME/apps
HWLOC_VER=1.11.5
JEMALLOC_VER=4.5.0
OTF2_VER=2.0
BOOST_VER=1.63.0
BOOST_SUFFIX=1_63_0
```

### #libfabric
```
cdc
cd libfabric
./configure --prefix=$INSTALL_ROOT/libfabric --disable-verbs --disable-usnic --disable-udp --disable-rxm --disable-rxd
make -j install
```

### #fabtests
```
cdc
cd fabtests
./configure --prefix=$INSTALL_ROOT/fabtests --with-libfabric=$INSTALL_ROOT/libfabric
make -j install
```

### #hwloc
```
cdb
wget --no-check-certificate https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-$HWLOC_VER.tar.gz
tar -xzf hwloc-$HWLOC_VER.tar.gz
cd hwloc-$HWLOC_VER
./configure --prefix=$INSTALL_ROOT/hwloc/$HWLOC_VER
make -j8 install
```

### #jemalloc
```
cdb
wget https://github.com/jemalloc/jemalloc/releases/download/$JEMALLOC_VER/jemalloc-$JEMALLOC_VER.tar.bz2
tar -xjf jemalloc-$JEMALLOC_VER.tar.bz2
cd jemalloc-$JEMALLOC_VER
./autogen.sh --prefix=$INSTALL_ROOT/jemalloc/$JEMALLOC_VER
make -j8 -k install
```

### #Boost
```
cdb
wget netcologne.dl.sourceforge.net/project/boost/boost/$BOOST_VER/boost_$BOOST_SUFFIX.tar.gz
tar -xzf boost_$BOOST_SUFFIX.tar.gz
cd boost_$BOOST_SUFFIX
./bootstrap.sh 
./b2 cxxflags="-std=c++11" --prefix=$INSTALL_ROOT/boost/$BOOST_VER --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```

### #OTF2 (for APEX)
```
cdb
wget http://www.vi-hps.org/upload/packages/otf2/otf2-$OTF2_VER.tar.gz
tar -xzf otf2-$OTF2_VER.tar.gz
cd otf2-$OTF2_VER/
./configure --prefix=$INSTALL_ROOT/otf2/$OTF2_VER --enable-shared
make -j8 install
```
