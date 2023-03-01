First log into the compute node that has GPU attached
```
[Niki.Zadeh@cadiscretionarygpu-11 ~]$
salloc -N 1
ssh nikizadeh-cadiscretionarygpu-00011-1-0001
```
Then on compute node [Niki.Zadeh@compute-0001 ~]$
```
. /contrib/$USER/spack/share/spack/setup-env.sh
export SPACK_USER_CONFIG_PATH=/contrib/$USER/.spack 
spack env activate myproject
which nvfortran
\rm ./gpu_offload_test2d; nvfortran -O2 -mp=gpu -stdpar gpu_offload_test2d.f90 -o gpu_offload_test2d;./gpu_offload_test2d
```