### Cross Compiling on OSX
```
export CROSS_COMPILER_ROOT=/usr/local/linaro/arm-linux-gnueabihf-raspbian
alias gcc=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-gcc
alias g++=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-g++
export       CC=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-gcc
export      CXX=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-g++
export CXXFLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export   CFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
export  LDFLAGS="-Wl,-rpath-link,$CROSS_COMPILER_ROOT/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf"
```

### CMake Toolchain File
```
set(CROSS_COMPILER_ROOT $ENV{CROSS_COMPILER_ROOT})
#
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_VERSION 1)

set(CMAKE_C_COMPILER ${CROSS_COMPILER_ROOT}/bin/arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER ${CROSS_COMPILER_ROOT}/bin/arm-linux-gnueabihf-g++)

set(CMAKE_FIND_ROOT_PATH ${CROSS_COMPILER_ROOT})
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

set(CMAKE_CXX_FLAGS "-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard" CACHE STRING "C++ flags" FORCE)
set(CMAKE_C_FLAGS "-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard" CACHE STRING "C flags" FORCE)
set(CMAKE_EXE_LINKER_FLAGS "-Wl,-rpath-link,${CROSS_COMPILER_ROOT}/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf" CACHE STRING "Linker flags" FORCE)
```

### Boost
contents of ~/user-config.jam
```
using gcc
    : pi
    : /usr/local/linaro/arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-g++
    : <compileflags>"-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__"
      <linkflags>"-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf"
    ;
```
```
./boostrap.sh
./b2 -d+2 toolset=gcc-pi target-os=linux architecture=arm address-model=32 abi=aapcs binary-format=elf --debug-configuration --without-python -s NO_BZIP2=1 --layout=versioned threading=multi link=shared variant=release --prefix=$HOME/pi/apps/boost-1_59_0 -j8 install
```

### hwloc
```
./configure --host=arm-linux-gnueabihf --prefix=/Users/biddisco/pi/apps/hwloc-1.11.2
make install
```

### cpptest : CMake
```
cmake \
 -DCMAKE_TOOLCHAIN_FILE=/Users/biddisco/pi/Toolchain-RaspberryPi.cmake \
 -DCMAKE_CXX_FLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__" \
 -DCMAKE_EXE_LINKER_FLAGS="-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf" \
 -DBoost_INCLUDE_DIR=$HOME/pi/apps/boost-1_59_0/include/boost-1_59/ \
 -DBoost_LIBRARY_DIR=$HOME/pi/apps/boost-1_59_0/lib \
 -DBoost_COMPILER=-gcc \
 ~/src/cpptest
```

### HPX
```
cmake --debug-try-compile \
 -DCMAKE_TOOLCHAIN_FILE=/Users/biddisco/pi/Toolchain-RaspberryPi.cmake \
 -DCMAKE_CXX_FLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard -D__arm__" \
 -DCMAKE_EXE_LINKER_FLAGS="-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf" \
 -DCMAKE_BUILD_TYPE=Debug \
 -DBoost_INCLUDE_DIR=$HOME/pi/apps/boost-1_59_0/include/boost-1_59/ \
 -DBoost_LIBRARY_DIR=$HOME/pi/apps/boost-1_59_0/lib \
 -DBOOST_UNDERLYING_THREAD_LIBRARY=/usr/local/linaro/arm-linux-gnueabihf-raspbian/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf/libpthread.so.0 \
 -DBoost_COMPILER=-gcc \
 -DHWLOC_ROOT=/Users/biddisco/pi/apps/hwloc-1.11.2 \
 -DHWLOC_LIBRARY=/Users/biddisco/pi/apps/hwloc-1.11.2/lib/libhwloc.so \
 -DHWLOC_INCLUDE_DIR=/Users/biddisco/pi/apps/hwloc-1.11.2/include \
 -DHPX_WITH_MALLOC=system \
 -DHPX_WITH_GENERIC_CONTEXT_COROUTINES=ON \
 ~/src/hpx 
```

### Sync with Pi
```
rsync -avzhe ssh /Users/biddisco/pi/apps/* pi@192.168.1.13:/home/pi/apps/
rsync -avzhe ssh --exclude CMakeFiles /Users/biddisco/pi/build/cpptest/ pi@192.168.1.13:/home/pi/build/cpptest
rsync -avzhe ssh --exclude CMakeFiles --exclude src --exclude tests --exclude examples --exclude plugins /Users/biddisco/pi/build/hpx/ pi@192.168.1.13:/home/pi/build/hpx

```

## Raspbian/Debian Disk Image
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
