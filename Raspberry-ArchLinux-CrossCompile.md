## clone pi compiler toolchain
```
cd /opt
sudo git clone https://github.com/raspberrypi/tools.git pi-tools
```
## configure environment for building
```
MY_UID=$(id -u biddisco)
MY_GID=$(id -g biddisco)
sudo mkdir /lib/arm-linux-gnueabihf
sudo chown $MY_UID:$MY_GID /lib/arm-linux-gnueabihf/
# mount remote filesystem
sshfs pi@pi:/lib/arm-linux-gnueabihf /lib/arm-linux-gnueabihf/
sudo mkdir /usr/lib/arm-linux-gnueabihf
sudo chown $MY_UID:$MY_GID /usr/lib/arm-linux-gnueabihf/
# mount remote filesystem
sshfs pi@pi:/usr/lib/arm-linux-gnueabihf /usr/lib/arm-linux-gnueabihf/
mkdir -p ~/mnt/pi
sshfs pi@pi:/ ~/mnt/pi
```
```
export CFLAGS="-fPIC"
export CXXFLAGS="-fPIC -ffast-math -std=c++14"
export LDCXXFLAGS=" -std=c++14"
```
## CMake Toolchain `pi-toolchain.cmake`
```
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_VERSION 1)
set(CMAKE_LIBRARY_ARCHITECTURE arm-linux-gnueabihf)

set( CMAKE_C_COMPILER   "/opt/pi-tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-gcc")
set( CMAKE_CXX_COMPILER "/opt/pi-tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-g++")

#set( CMAKE_C_COMPILER   "/usr/bin/arm-linux-gnueabihf-gcc")
#set( CMAKE_CXX_COMPILER "/usr/bin/arm-linux-gnueabihf-g++")

#set(CMAKE_FIND_ROOT_PATH "/opt/pi-tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/arm-linux-gnueabihf/sysroot/")
set(CMAKE_FIND_ROOT_PATH "/home/biddisco/mnt/pi")

#set(CMAKE_CXX_FLAGS "-Wl,-rpath-link,/home/biddisco/mnt/pi/lib/arm-linux/gnueabihf" CACHE STRING "" FORCE)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

include_directories(/home/biddisco/mnt/pi/usr/include/arm-linux-gnueabihf/)
```
## Environment
```
alias       gcc=/usr/bin/arm-linux-gnueabihf-gcc
alias       g++=/usr/bin/arm-linux-gnueabihf-g++
#
export       CC=/usr/bin/arm-linux-gnueabihf-gcc
export      CXX=/usr/bin/arm-linux-gnueabihf-g++
export CXXFLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
export   CFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
export  LDFLAGS="-Wl,-rpath-link,/usr/arm-linux-gnueabihf/lib"
```
## Boost
```
# contents of $HOME/user-config.jam
using gcc
    : pi
    : /usr/bin/arm-linux-gnueabihf-g++
    : <compileflags>"-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
      <linkflags>"-Wl,-rpath-link,/usr/arm-linux-gnueabihf/lib"
    ;
```
```
./b2 toolset=gcc-pi target-os=linux architecture=arm \
 address-model=32 abi=aapcs binary-format=elf \
 threading=multi link=shared variant=release \
 --debug-configuration --without-python -s NO_BZIP2=1 \
 --layout=versioned \
 --prefix=$HOME/pi/apps/boost-1_65_0 \
 --without-mpi --without-python --without-graph --without-graph_parallel \
 -j8 install
```
## cpptest
```
cmake \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDFLAGS" \
 -DCMAKE_C_FLAGS="$CFLAGS" \
 -DBOOST_ROOT=$HOME/pi/apps/boost-1_65_0 \
 -DBoost_NO_SYSTEM_PATHS=ON \
 -DBOOST_INCLUDEDIR=$HOME/pi/apps/boost-1_65_0/include/boost-1_65/ \
 -DBOOST_LIBRARYDIR=$HOME/pi/apps/boost-1_65_0/lib/ \
 -DBoost_NO_BOOST_CMAKE=ON \
 -DBoost_COMPILER=-gcc \
 ~/pi/src/cpptest/
```
## HPX
```
cmake \ 
 -DCMAKE_THREAD_LIBS_INIT=/usr/arm-linux-gnueabihf/lib/libpthread.so \
 -DHWLOC_ROOT=$HOME/pi/apps/hwloc-2.0.2 \
 -DBOOST_ROOT=$HOME/pi/apps/boost-1_65_0 \
 -DBoost_NO_SYSTEM_PATHS=ON \
 -DBOOST_INCLUDEDIR=$HOME/pi/apps/boost-1_65_0/include/boost-1_65/ \
 -DBOOST_LIBRARYDIR=$HOME/pi/apps/boost-1_65_0/lib \
 -DBOOST_UNDERLYING_THREAD_LIBRARY=/usr/arm-linux-gnueabihf/lib/libpthread.so \
 -DBoost_NO_BOOST_CMAKE=ON \
 -DBoost_COMPILER=-gcc \
 -DBoost_DEBUG=OFF \
 -DHPX_WITH_MALLOC=system \
 -DCMAKE_CXX_FLAGS="$CXXFLAGS" \
 -DCMAKE_EXE_LINKER_FLAGS="$LDFLAGS" \
 -DCMAKE_C_FLAGS="$CFLAGS" \
 -DHPX_WITH_CXX14=ON \
 -DHPX_WITH_CXX17=OFF \
 -DHPX_WITH_GENERIC_CONTEXT_COROUTINES=ON \
 ~/pi/src/hpx-master
```
## update_pi.sh
```
#!/bin/bash -x

SRC=$HOME/pi/build/
DST=/home/pi/build
HOST=pi@pi
EXCLUDES='--exclude=.git --exclude=boost* --exclude=*.o --exclude=*CMakeFiles*'

echo "mirroring to $HOST:$DST"

rsync -avzrhu --times --stats --checksum --acls --itemize-changes --progress \
   --out-format='[%i] (bytes: %-10l) %-100n' \
   --exclude .ptp-sync --exclude .ptp-sync-folder $EXCLUDES \
   $SRC $HOST:$DST
```
