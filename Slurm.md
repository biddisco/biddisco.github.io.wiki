### To get the SLURM ENV$ vars
```
export | grep SLURM | awk '{print $3}' | sed 's/SLURM/export SLURM/g'
```

### DDT
```
export ALLINEA_IGNORE_MPI_RANK_ERRORS=1
```