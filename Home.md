### script snippets
```
# debug mpi job by running over and over again with gdb attached until it crashes
# large fonts = -fn 10x20
# -e execute ... on start
# -ex=run : run the process automatically on gdb start  
# -ex=quit : quit gdb on process exit automatically 
# -ex='set confirm on' : prompt for quit if there was an error - hit 'n' to debug 

for i in {1..100}; do srun -n 2 xterm -fn 10x20 -e gdb -ex='set confirm on' -ex=run -ex=quit --args bin/mpi_ring_async_executor_test ; done
```
```
# run a job many times, and count fails

tries=100; count=0; for i in `seq 1 $tries`; do echo $i; output=`bin/thing --hpx:queuing=shared-priority 2>&1 > xxx.x`; if [ -z "$output" ]; then count=$(($count+1)); else break; fi; done; echo "$count out of $tries completed successfully"

mpiexec -n 2 --oversubscribe konsole -e gdb -ex='set confirm on' -ex=run -ex=quit --args /home/biddisco/build/ghex/benchmarks/transport/ghex_p2p_bi_ft_avail_mt_libfabric 500000 1 4
```
```
# extract settings from existing cmake build
cmake -L . > ../build-rma.txt

# convert to equivalent cmake command line string
grep -E "PARCELPORT|LIBFABRIC|NETWORK" ../build-rma.txt | grep -v _MPI | grep -v " " | sed 's/^/ -D/g' | sed 's/$/ \\/g'

# extract all cache settings
cmake -L . 2>&1 | grep -A 999 -- "-- Cache values" | grep -v -- "--" | sed 's/^/ -D/g' | tr '\n' ' ' ; echo 
```
```
# run valgrind on mpi job and store output for each rank
cmd="mpiexec -n 1 --oversubscribe valgrind --leak-check=full /home/biddisco/build/ghex/tests/transport/test_context_libfabric"

# loop over above command N times and stop when it fails
tries=1; count=0; for i in `seq 1 $tries`; do echo $i; output=`$cmd `; if [ $? -eq 0 ]; then count=$(($count+1)); else break; fi; done; echo "$count out of $tries completed successfully"
```
```
# enable ptrace
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```
```
# LOG messages with libfabric
export UGNI_DEBUG=10
FI_LOG_LEVEL=info OMP_NUM_THREADS=2 LIBFABRIC_ENDPOINT_TYPE=scalable srun --unbuffered -n 1 /scratch/snx3000/biddisco/ghexbuild/benchmarks/transport/ghex_p2p_pp_ft_avail_mt_libfabric 5 1000000 8
FI_LOG_LEVEL=debug OMP_NUM_THREADS=2 LIBFABRIC_ENDPOINT_TYPE=scalable srun --unbuffered -n 1 /scratch/snx3000/biddisco/ghexbuild/benchmarks/transport/ghex_p2p_pp_ft_avail_mt_libfabric 5 1000000 8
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
