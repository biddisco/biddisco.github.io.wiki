### Output one file per node, unbuffered
```
srun -n 2 -u --output job.%j.%n
```
### To get the SLURM ENV$ vars from an allocation
```
export | grep SLURM | awk '{print $3}' | sed 's/SLURM/export SLURM/g'
```
### To get the SLURM ENV$ vars from a compute node
```
srun -n 1 --nodelist nid02138 /bin/bash -c export | grep SLURM | awk '{print $3}' | sed 's/SLURM/export SLURM/g'
```
### To write the launch script for a job in the queue
```
scontrol write batch_script <JOB_NUMBER>
```
### DDT
```
export ALLINEA_IGNORE_MPI_RANK_ERRORS=1
```