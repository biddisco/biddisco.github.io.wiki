### OpenMPI enable debugging logs
```
ompi_info -a | grep verbose | sed 's/[^"]*\"\([^"]*\)\".*/export OMPI_MCA_\1=9/' | grep export 
```

### pika: Bind openmpi to cores on laptop
```
# openmpi : 4 cores per rank
mpirun -n 2 --map-by socket:PE=4 --bind-to core /home/biddisco/build/pika-mpi/bin/mpi_ring_async_sender_receiver_test --iterations=5000 --rounds=100 --standalone --pika:print-bind 
```
```
*******************************************************************************
MPI rank: 1
   0: PU L#8(P#8), Core L#4(P#16), Socket L#0(P#0), on pool "default"
   1: PU L#10(P#10), Core L#5(P#20), Socket L#0(P#0), on pool "default"
   2: PU L#12(P#12), Core L#6(P#24), Socket L#0(P#0), on pool "default"
   3: PU L#13(P#13), Core L#7(P#25), Socket L#0(P#0), on pool "default"
*******************************************************************************
MPI rank: 0
   0: PU L#0(P#0), Core L#0(P#0), Socket L#0(P#0), on pool "default"
   1: PU L#2(P#2), Core L#1(P#4), Socket L#0(P#0), on pool "default"
   2: PU L#4(P#4), Core L#2(P#8), Socket L#0(P#0), on pool "default"
   3: PU L#6(P#6), Core L#3(P#12), Socket L#0(P#0), on pool "default"
CSVData-2, in_flight, 128, ranks, 2, threads, 4, iterations, 5000, rounds, 100, completion_mode, 0, message-size, 64, polling-size, 16, time, 5.702773131, 
```

### pika: Bind mpich to cores on laptop (nearly)
```
# mpich 4 cores per rank (8 hwthreads allocated)
HYDRA_TOPO_DEBUG=1 mpiexec -n 2 -bind-to hwthread:8 bin/mpi_ring_async_sender_receiver_test --iterations=5000 --rounds=100 --standalone --pika:print-bind --pika:threads=4
```

### Debug mpi using xterm, rerun until fail
```
# debug mpi job by running over and over again with gdb attached until it crashes
# large fonts = -fn 10x20
# -e execute ... on start
# -ex=run : run the process automatically on gdb start  
# -ex=quit : quit gdb on process exit automatically 
# -ex='set confirm on' : prompt for quit if there was an error - hit 'n' to debug 

for i in {1..100}; do srun -n 2 xterm -fn 10x20 -e gdb -ex='set confirm on' -ex=run -ex=quit --args bin/mpi_ring_async_executor_test ; done
```
### Debug mpi using konsole, rerun until fail
```
MPIEXEC=/home/biddisco/opt/spack/linux-pop22-skylake/gcc-11.2.0/openmpi-4.1.4-yadbxjn7xhliqg75mdlexnes3uo3sxv7/bin/mpiexec
MPIARGS='-n 4 --bind-to core --map-by node:PE=2'
APPEXEC=/home/biddisco/build/pika/bin/mpi_ring_async_sender_receiver_test
APPARGS='--message-bytes=3200000 --iterations=1 --standalone -Ipika.stacks.use_guard_pages=0 --pika:threads=2 --rounds=100 --output'
for i in {1..100}; do $MPIEXEC $MPIARGS konsole -e gdb -ex='set confirm on' -ex=run -ex=quit --args $APPEXEC $APPARGS ; done
```
### run a job many times, and count fails
```
tries=100; count=0; for i in `seq 1 $tries`; do echo $i; output=`bin/thing --hpx:queuing=shared-priority 2>&1 > xxx.x`; if [ -z "$output" ]; then count=$(($count+1)); else break; fi; done; echo "$count out of $tries completed successfully"

mpiexec -n 2 --oversubscribe konsole -e gdb -ex='set confirm on' -ex=run -ex=quit --args /home/biddisco/build/ghex/benchmarks/transport/ghex_p2p_bi_ft_avail_mt_libfabric 500000 1 4
```
### extract settings from existing cmake build
```
cmake -L . > ../build-rma.txt

# convert to equivalent cmake command line string
grep -E "PARCELPORT|LIBFABRIC|NETWORK" ../build-rma.txt | grep -v _MPI | grep -v " " | sed 's/^/ -D/g' | sed 's/$/ \\/g'

# extract all cache settings
cmake -L . 2>&1 | grep -A 999 -- "-- Cache values" | grep -v -- "--" | sed 's/^/ -D/g' | tr '\n' ' ' ; echo 
```
### run valgrind on mpi job and store output for each rank
```
cmd="mpiexec -n 1 --oversubscribe valgrind --leak-check=full /home/biddisco/build/ghex/tests/transport/test_context_libfabric"

# loop over above command N times and stop when it fails
tries=1; count=0; for i in `seq 1 $tries`; do echo $i; output=`$cmd `; if [ $? -eq 0 ]; then count=$(($count+1)); else break; fi; done; echo "$count out of $tries completed successfully"
```
### enable ptrace
```
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```
### LOG messages with libfabric
```
export UGNI_DEBUG=10
FI_LOG_LEVEL=info OMP_NUM_THREADS=2 LIBFABRIC_ENDPOINT_TYPE=scalable srun --unbuffered -n 1 /scratch/snx3000/biddisco/ghexbuild/benchmarks/transport/ghex_p2p_pp_ft_avail_mt_libfabric 5 1000000 8
FI_LOG_LEVEL=debug OMP_NUM_THREADS=2 LIBFABRIC_ENDPOINT_TYPE=scalable srun --unbuffered -n 1 /scratch/snx3000/biddisco/ghexbuild/benchmarks/transport/ghex_p2p_pp_ft_avail_mt_libfabric 5 1000000 8
```
