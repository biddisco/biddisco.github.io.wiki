## brisi
### trilinos
```
cmake \
 -DTrilinos_ASSERT_MISSING_PACKAGES=OFF \
 -DTrilinos_ENABLE_ALL_OPTIONAL_PACKAGES=OFF \
 -DTrilinos_ENABLE_ALL_PACKAGES=OFF \
 -DTPL_BLAS_LIBRARIES=/opt/cray/libsci/13.0.3/gnu/49/x86_64/lib/libsci_gnu_49_mpi.so \
 -DTPL_LAPACK_LIBRARIES=/opt/cray/libsci/13.0.3/gnu/49/x86_64/lib/libsci_gnu_49_mpi.so \
 -DTPL_ENABLE_MPI=ON \
 -DTrilinos_ENABLE_Zoltan2=ON \
 /project/csvis/biddisco/src/trilinos
```