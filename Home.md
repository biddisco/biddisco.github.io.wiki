### script snippets
```
# extract settings from existing cmake build
cmake -L . > ../build-rma.txt
# convert to equivalent cmake command line string
grep -E "PARCELPORT|LIBFABRIC|NETWORK" ../build-rma.txt | grep -v _MPI | grep -v " " | sed 's/^/ -D/g' | sed 's/$/ \\/g'
```
```
# run valgrind on mpi job and store output for each rank
cmd="/home/biddisco/spack/linux-pop20-skylake/gcc-8.4.0/openmpi-3.1.6-y344sa2o3ko3tsam3mlpcxdhovzuhmoa/bin/mpiexec -n 1 --oversubscribe valgrind --leak-check=full /home/biddisco/build/ghex/tests/transport/test_context_libfabric"
```
```
# loop over above command N times and stop when it fails
tries=1; count=0; for i in `seq 1 $tries`; do echo $i; output=`$cmd `; if [ $? -eq 0 ]; then count=$(($count+1)); else break; fi; done; echo "$count out of $tries completed successfully"
```
```
# enable ptrace
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```

* [[greina x86 gcc]]
* [[Mac OSX]]
* [[bbpviz]]
* [[monch]]
* [[daint]]
* [[BGAS]]
* [[brisi]]
* [[windows]]
* Raspberry Pi
    * [[Raspberry ArchLinux CrossCompile]]
    * [[Raspberry MacOSX CrossCompile]]
