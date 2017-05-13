# Setting up
### Short password
```
vi /etc/pam.d/common-password
```
add `minline=0` remove `obscure`

### Add Raspberry packages 
```
/etc/apt/sources.list
```
add `deb http://archive.raspberrypi.org/debian/ jessie main`

Maybe use
```
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 7FA3303E
apt-get update
# can only use this on raspian :(
apt-get install raspi-config
```
### Mount batty nfs
get nfs packages
```
apt-get update ; apt-get upgrade ; apt-get install autofs nfs-kernel-server nfs-common
```
add to `/etc/fstab`
```
192.168.1.31:/Download /mnt/batty nfs nolock 0 0
```

### Enable SSH
```
sudo vi /etc/ssh/sshd_config
```
Search for `PermitRootLogin` and change it to `yes`

# Compiling 
### Flags for Pi 3
```
-DCMAKE_CXX_FLAGS="-std=c++11 -mcpu=cortex-a53 -mfpu=neon-fp-armv8 -mfloat-abi=hard"
```

### Cross Compiling on OSX
Make sure the compiler is specified in this terminal session
```
export CROSS_COMPILER_ROOT=/usr/local/linaro/arm-linux-gnueabihf-raspbian
alias       gcc=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-gcc
alias       g++=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-g++
export       CC=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-gcc
export      CXX=$CROSS_COMPILER_ROOT/bin/arm-linux-gnueabihf-g++
export CXXFLAGS="-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
export   CFLAGS="-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
export  LDFLAGS="-Wl,-rpath-link,$CROSS_COMPILER_ROOT/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf"
```
### To check ARM flags set by the compiler
```
g++ -dM -E - < /dev/null | grep ARM
```
### CMake Toolchain File
Assumes that the CROSS_COMPILER_ROOT env var is set in accordance with the above terminal settings
```
# Use a variable to make maintenance easier
set(CROSS_COMPILER_ROOT $ENV{CROSS_COMPILER_ROOT})

# Default system settings
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_VERSION 1)

# Make sure the correct compiler is used
set(CMAKE_C_COMPILER ${CROSS_COMPILER_ROOT}/bin/arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER ${CROSS_COMPILER_ROOT}/bin/arm-linux-gnueabihf-g++)

# Set search parmas for cmake find...
set(CMAKE_FIND_ROOT_PATH ${CROSS_COMPILER_ROOT})
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

# force compiler flags at startup so we don't forget them
set(CMAKE_CXX_FLAGS "-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard" CACHE STRING "C++ flags" FORCE)
set(CMAKE_C_FLAGS "-mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard" CACHE STRING "C flags" FORCE)
set(CMAKE_EXE_LINKER_FLAGS "-Wl,-rpath-link,${CROSS_COMPILER_ROOT}/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf" CACHE STRING "Linker flags" FORCE)

# help cmake use the right thread library
set(DCMAKE_THREAD_LIBS_INIT ${CROSS_COMPILER_ROOT}/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf/libpthread.so.0)
```

### Boost
Make sure ~/user-config.jam contains an entry of this kind to set compiler defaults for the toolchain
```
using gcc
    : pi
    : /usr/local/linaro/arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-g++
    : <compileflags>"-std=c++14 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard"
      <linkflags>"-Wl,-rpath-link,/usr/local/linaro/arm-linux-gnueabihf-raspbian/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf"
    ;
```
Read https://svn.boost.org/trac/boost/ticket/11968 for details of alignment bug in lockfree queue
```
./bootstrap.sh
./b2 -d+2 toolset=gcc-pi target-os=linux architecture=arm address-model=32 abi=aapcs binary-format=elf --debug-configuration --without-python -s NO_BZIP2=1 --layout=versioned threading=multi link=shared variant=release --prefix=$HOME/pi/apps/boost-1_59_0 -j8 install
```

### hwloc
```
wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.2.tar.bz2
tar -xjf hwloc-1.11.2.tar.bz2
```
```
./configure --host=arm-linux-gnueabihf --prefix=/Users/biddisco/pi/apps/hwloc-1.11.2
make install
```

### jemalloc
```
wget https://github.com/jemalloc/jemalloc/releases/download/4.1.0/jemalloc-4.1.0.tar.bz2
tar -xjf jemalloc-4.1.0.tar.bz2
```
```
./configure --host=arm-linux-gnueabihf --prefix=/Users/biddisco/pi/apps/jemalloc-4.1.0
make install
```

### cpptest : CMake
```
cmake \
 -DCMAKE_TOOLCHAIN_FILE=/Users/biddisco/pi/Toolchain-RaspberryPi.cmake \
 -DBoost_INCLUDE_DIR=$HOME/pi/apps/boost-1_59_0/include/boost-1_59/ \
 -DBoost_LIBRARY_DIR=$HOME/pi/apps/boost-1_59_0/lib \
 -DBoost_COMPILER=-gcc \
 ~/src/cpptest
```

### HPX
Specify lib and include for hwloc and jemalloc because we turned off searching for find... in our cmake toolchain file
```
cmake --debug-try-compile \
 -DCMAKE_TOOLCHAIN_FILE=$HOME/pi/Toolchain-RaspberryPi.cmake \
 -DCMAKE_BUILD_TYPE=Release \
 -DBoost_INCLUDE_DIR=$HOME/pi/apps/boost-1_59_0/include/boost-1_59/ \
 -DBoost_LIBRARY_DIR=$HOME/pi/apps/boost-1_59_0/lib \
 -DBOOST_UNDERLYING_THREAD_LIBRARY=$CROSS_COMPILER_ROOT/arm-linux-gnueabihf/libc/lib/arm-linux-gnueabihf/libpthread.so.0 \
 -DBoost_COMPILER=-gcc \
 -DHWLOC_ROOT=$HOME/pi/apps/hwloc-1.11.2 \
 -DHWLOC_LIBRARY=$HOME/pi/apps/hwloc-1.11.2/lib/libhwloc.so \
 -DHWLOC_INCLUDE_DIR=$HOME/pi/apps/hwloc-1.11.2/include \
 -DHPX_WITH_MALLOC=jemalloc \
 -DJEMALLOC_ROOT=$HOME/pi/apps/jemalloc-4.1.0 \
 -DJEMALLOC_LIBRARY=$HOME/pi/apps/jemalloc-4.1.0/lib/libjemalloc.so \
 -DJEMALLOC_INCLUDE_DIR=$HOME/pi/apps/jemalloc-4.1.0/include \
 -DHPX_WITH_GENERIC_CONTEXT_COROUTINES=OFF \
 -DSITE:STRING="Raspberry-Pi-2-release" \
 -DDART_TESTING_TIMEOUT:STRING=120 \
 ~/src/hpx 
```
```
make tests.unit.parallel
make examples
make all
```

### Sync with Pi
NB. On my network : Pi eth0 addr is 192.168.1.62 : Pi wlan addr is 192.168.1.13
```
# main apps, boost, hwloc, jemalloc
rsync -avzhe ssh /Users/biddisco/pi/apps/* pi@192.168.1.62:/home/pi/apps/
# hpx build tree
rsync -avzhe ssh --exclude CMakeFiles --exclude src --exclude examples --exclude plugins /Users/biddisco/pi/build/hpx pi@192.168.1.62:/home/pi/build
# cpptest build tree
rsync -avzhe ssh --exclude CMakeFiles /Users/biddisco/pi/build/cpptest/ pi@192.168.1.62:/home/pi/build/cpptest

```
## Making tests run on the Pi
```
export LD_LIBRARY_PATH=/home/pi/build/hpx/lib:/home/pi/apps/boost-1_59_0/lib:/home/pi/apps/hwloc-1.11.2/lib:/home/pi/apps/jemalloc-4.1.0/lib
```
Adjust paths accordingly
```
host_python=/usr/local/bin/python
dest_python=/usr/bin/python
host_build=/Users/biddisco/pi/build
dest_build=/home/pi/build
host_cmake=/usr/local/Cellar/cmake/3.5.1
dest_cmake=/usr/local
find  . -type f -name \*.cmake -exec sed -i "s,$host_python,$dest_python,g" '{}' \;
find  . -type f -name \*.cmake -exec sed -i "s,$host_build,$dest_build,g" '{}' \;
find  . -type f -name \*.tcl   -exec sed -i "s,$host_build,$dest_build,g" '{}' \;
find  . -type f -name \*.cmake -exec sed -i "s,$host_cmake,$dest_cmake,g" '{}' \;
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
sudo dd bs=1m if=2017-01-11-raspbian-jessie-lite.img of=/dev/rdisk2
diskutil eject /dev/disk2
```
### mount then fix sdcard in virtualbox
```
diskutil unmountDisk /dev/disk2
sudo VBoxManage internalcommands createrawvmdk -filename ./sdcard.vmdk -rawdisk /dev/disk2

```