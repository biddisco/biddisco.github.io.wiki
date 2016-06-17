### GCC
```
module load module load gcc/5.3.0
```

### HWLoc 
```
cd /home/haidar/cscs
wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.3.tar.gz
tar -xzf hwloc-1.11.3.tar.gz
cd hwloc-1.11.3
...
./configure --prefix=/home/haidar/cscs/install/hwloc-1.11.3
make -j8 install
```

### JEmalloc
```
cd /home/haidar/cscs
wget https://github.com/jemalloc/jemalloc/releases/download/4.2.1/jemalloc-4.2.1.tar.bz2
tar -xjf jemalloc-4.2.1.tar.bz2
cd jemalloc-4.2.1
./configure --prefix=/home/haidar/cscs/install/jemalloc-4.2.1
make -j8 install
```

### Boost : ONLY use version 1.59
```
cd /home/haidar/cscs
wget http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz
tar -xzf boost_1_59_0.tar.gz
cd boost_1_59_0
./bootstrap.sh --prefix=/home/haidar/cscs/install/boost-1_59_0
./b2 cxxflags="-std=c++11" --prefix=/home/haidar/cscs/install/boost-1_59_0 --layout=versioned threading=multi link=shared variant=release,debug address-model=64 -j8 install
```