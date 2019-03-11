### Greina
on a compute node to ensure valib libs are present
```sh
git clone git@github.com:openucx/ucx.git
cd ucx
./autogen.sh
./configure --prefix=$HOME/apps/ucx --with-verbs --disable-numa
```
To run perf test
```sh
# on server node
$HOME/apps/ucx2/bin/ucx_perftest 
# on client node
$HOME/apps/ucx2/bin/ucx_perftest greina11 -t am_lat -d mlx5_0:1 -x rc
```