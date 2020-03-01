### script snippets
```
# extract settings from existing cmake build
cmake -L . > ../build-rma.txt
# convert to equivalent cmake command line string
grep -E "PARCELPORT|LIBFABRIC|NETWORK" ../build-rma.txt | grep -v _MPI | grep -v " " | sed 's/^/ -D/g' | sed 's/$/ \\/g'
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
