## Linux laptop, sockets only
```
./configure --prefix=/home/biddisco/apps/libfabric --disable-verbs --disable-usnic --disable-udp --disable-rxm --disable-rxd
make -j4
make install
```