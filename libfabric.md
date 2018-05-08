## Settings
export INSTALL_ROOT=$HOME/apps

## Linux : libfabric compilation, sockets only
```
git clone git@github.com:ofi-cray/libfabric-cray.git
```
Note : As of 18-04-2018 using SHA fdce96249020eddbb97e3ad521b28576c315d1f3
```
./configure --prefix=$INSTALL_ROOT/libfabric --disable-verbs --disable-usnic --disable-udp --disable-rxm --disable-rxd
make -j4
make install
```

## Linux : HPX with libfabric 
```
-DCMAKE_BUILD_TYPE=Debug \
-DLIBFABRIC_ROOT=$INSTALL_ROOT/libfabric \
-DHPX_WITH_NETWORKING=ON \
-DHPX_WITH_PARCELPORT_LIBFABRIC=ON \
-DHPX_WITH_PARCELPORT_MPI=OFF \
-DHPX_WITH_PARCELPORT_TCP=ON \
-DHPX_WITH_PARCEL_COALESCING=OFF \
-DHPX_PARCELPORT_LIBFABRIC_ENDPOINT=RDM \
-DHPX_PARCELPORT_LIBFABRIC_MAX_PREPOSTS=32 \
-DHPX_PARCELPORT_LIBFABRIC_MEMORY_CHUNK_SIZE=4096 \
-DHPX_PARCELPORT_LIBFABRIC_MEMORY_COPY_THRESHOLD=4096 \
-DHPX_PARCELPORT_LIBFABRIC_PROVIDER=sockets \
-DHPX_PARCELPORT_LIBFABRIC_THROTTLE_SENDS=16 \
-DHPX_PARCELPORT_LIBFABRIC_USE_CUSTOM_SCHEDULER=OFF \
-DHPX_PARCELPORT_LIBFABRIC_WITH_BOOTSTRAPPING=FALSE \
-DHPX_PARCELPORT_LIBFABRIC_WITH_DEV_MODE=ON \
-DHPX_PARCELPORT_LIBFABRIC_WITH_LOGGING=ON \
-DHPX_PARCELPORT_LIBFABRIC_WITH_PERFORMANCE_COUNTERS=OFF \
```
## Build example using parcelport
```
make -j4 osu_latency_exe
```
## Run example using parcelport
```
bin/osu_latency -Ihpx.parcel.bootstrap=tcp -Ihpx.parcel.libfabric.enable=1 
```

## Design notes
