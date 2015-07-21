# Monch
### MongoDB 
Without need to create compiler wrappers, use propagate setting tom pass ENV vars to scons
```
~/apps/monch/scons/bin/scons --propagate-shell-environment --prefix=/users/biddisco/apps/monch/mongodb-r3.03 --cxx=/apps/monch/gcc/4.9.0/bin/g++ --cc=/apps/monch/gcc/4.9.0/bin/gcc --config=force all
```
create init.sh with contents
```
module load gcc/4.9.0
export GCC_ROOT=/apps/monch/gcc/4.9.0
export LD_LIBRARY_PATH=/apps/monch/mpc/1.0.1/lib:/apps/monch/mpfr/3.1.2/lib:/apps/monch/gmp/5.1.2/lib:$LD_LIBRARY_PATH
```
create g++wrapper with contents
```
#!/bin/bash
# setup all environment I need, e.g. it sets GCC_ROOT and LD_LIBRARY_PATH
source /mnt/lnec/biddisco/build/init.sh
$GCC_ROOT/bin/g++ $@
```
create gccwrapper with contents
```
#!/bin/bash
# setup all environment I need, e.g. it sets GCC_ROOT and LD_LIBRARY_PATH
source /mnt/lnec/biddisco/build/init.sh
$GCC_ROOT/bin/gcc $@
```
compile MongoDB using scons
```
~/apps/monch/scons/bin/scons all --prefix=/users/biddisco/apps/monch/mongodb-r3.03 --cxx=/mnt/lnec/biddisco/build/g++wrapper --cc=/mnt/lnec/biddisco/build/gccwrapper --config=force
```
#Spin glass master project
```

```
