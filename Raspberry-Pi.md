### Raspbian/Debian Disk Image
```
wget http://director.downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2016-03-18/2016-03-18-raspbian-jessie-lite.zip
unzip 2016-03-18-raspbian-jessie-lite.zip
```
### Burn image to SD card
```
diskutil list
diskutil unmountDisk /dev/disk2
sudo dd bs=1m if=2016-03-18-raspbian-jessie-lite.img of=/dev/rdisk2
```
## Cross Compiling on OSX
```
export CXXFLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export   CFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export  LDFLAGS="-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian//arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf"
```
### CMake Toolchain File
```
# this one is important
SET(CMAKE_SYSTEM_NAME Linux)
#this one not so much
SET(CMAKE_SYSTEM_VERSION 1)

# specify the cross compiler
SET(CMAKE_C_COMPILER /usr/local/linaro/arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-gcc)

SET(CMAKE_CXX_COMPILER /usr/local/linaro/arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-g++)

# where is the target environment
SET(CMAKE_FIND_ROOT_PATH /usr/local/linaro/arm-linux-gnueabihf-raspbian)

# search for programs in the build host directories
SET(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
# for libraries and headers in the target directories
SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```
### cpptest : CMake
```
cmake -DCMAKE_TOOLCHAIN_FILE=/Users/biddisco/pi/Toolchain-RaspberryPi.cmake -DCMAKE_CXX_FLAGS=-std=c++14 -DCMAKE_EXE_LINKER_FLAGS="-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian//arm-linux-gnueabihf/libc/usr/lib/arm-linux-gnueabihf" -DBoost_INCLUDE_DIR=$HOME/pi/apps/boost-1_59_0/include/boost-1_59/ -DBoost_LIBRARY_DIR=$HOME/pi/apps/boost-1_59_0/lib -DBoost_COMPILER=-gcc ~/src/cpptest/
```
### Sync with Pi
```
rsync -avzhe ssh /Users/biddisco/pi/apps/* pi@192.168.1.13:/home/pi/apps/
rsync -avzhe ssh --exclude CMakeFiles /Users/biddisco/pi/build/cpptest/ pi@192.168.1.13:/home/pi/build/cpptest
```
### Boost
```
./boostrap.sh
./b2 -d+2 toolset=gcc-pi target-os=linux architecture=arm address-model=32 abi=aapcs binary-format=elf --debug-configuration --without-python -s NO_BZIP2=1 --layout=versioned threading=multi link=shared variant=release --prefix=$HOME/pi/apps/boost-1_59_0 -j8 install
```
### hwloc
```
./configure --host=arm-linux-gnueabi --prefix=/Users/biddisco/pi/apps/hwloc-1.11.2
make install
```

# older stuff below here (ubuntu used for cross compile)

# Raspberry Pi (32bit builds)
Using Ubuntu virtual box, setup for cross compilation
```
export CXXFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export   CFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export PATH=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-g++:$PATH
alias gcc=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc
alias g++=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-g++
```
### hwloc
```
./configure --host=arm-linux --prefix=/home/biddisco/apps/hwloc-1.10.1
```
### Boost
contents of ~/user-config.jam
```
using gcc : pi :
  /home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-g++ :
  <compileflags>"-D__arm__ -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
;
```
Build boost using 
```
./bootstrap.sh --prefix=/home/biddisco/apps/boost-1_58_0
./b2 -d+2 toolset=gcc-pi architecture=arm address-model=32 abi=aapcs binary-format=elf --debug-configuration --without-python -s NO_BZIP2=1 --layout=versioned threading=multi link=shared variant=release --prefix=/home/biddisco/apps/boost-1_58_0 -j8 install
```
### HPX
Toolchain file (work in progress)
```
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_CROSSCOMPILING ON)

# specify the cross compiler
SET(CMAKE_C_COMPILER /home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc)
SET(CMAKE_CXX_COMPILER /home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-g++)

# where is the target environment
SET(CMAKE_FIND_ROOT_PATH /home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64)

# search for programs in the build host directories
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
#set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
#set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
#set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

SET (CMAKE_CXX_FLAGS "-std=c++11 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard --sysroot=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc --sysroot=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc")
SET (CMAKE_C_FLAGS "-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard --sysroot=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc")
set(HPX_WITH_GENERIC_CONTEXT_COROUTINES ON CACHE BOOL "enable generic coroutines")
set(BOOST_UNDERLYING_PTHREAD_LIBRARY /home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc/usr/lib/arm-linux-gnueabihf/libpthread.so)
```
And build with cmake
```
cmake --debug-try-compile \
-DCMAKE_BUILD_TYPE=Debug \
-DCMAKE_TOOLCHAIN_FILE=/home/biddisco/pi/CMakeRaspberryToolchain.cmake \
-DBOOST_ROOT=/home/biddisco/apps/boost-1_58_0 \
-DBoost_INCLUDE_DIR=/home/biddisco/apps/boost-1_58_0/include/boost-1_58 \
-DBOOST_LIBRARYDIR=/home/biddisco/apps/boost-1_58_0/lib \
-DHWLOC_ROOT=/home/biddisco/apps/hwloc-1.10.1 \
-DHPX_WITH_MALLOC=system \
-DCMAKE_CXX_FLAGS="-std=c++11 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard --sysroot=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc" \
-DBoost_COMPILER=-gcc \
-DBOOST_UNDERLYING_THREAD_LIBRARY=/home/biddisco/pi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/arm-linux-gnueabihf/libc/usr/lib/arm-linux-gnueabihf/libpthread.so \
-DHPX_WITH_GENERIC_CONTEXT_COROUTINES=ON \
~/src/hpx
```
