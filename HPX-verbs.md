### Setup args
```
HPX_ARGS='--hpx:agas=greina14:7910 --hpx:localities=2 -Ihpx.parcel.tcp.enable=1 -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.verbs.enable=1 --hpx:threads=1'
```

### Launch using mpiexec
```
mpiexec -hostlist greina14,greina15 -n 1 bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 : -n 1 bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```

### greina14
```
bin/check_hpxm $HPX_ARGS --hpx:console --file=result.hdf5 

```
### greina15
```
bin/check_hpxm $HPX_ARGS --hpx:worker --file=result.hdf5
```

