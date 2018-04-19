These are notes on how to build/run on anl theta

# ocean solo runs

## Compile

### Intel17
```
cd MOM6-examples
#Credits to Tom Robinson for the theta-intel_avx.mk and env.cshrc
#cp ~trobinso/warsaw/build_avx512_intel17/intel.mk.avx src/mkmf/templates/theta-intel_avx.mk
#cp ~trobinso/warsaw/build_avx512_intel17/env.cshrc src/mkmf/templates/theta-intel17.envs

source src/mkmf/templates/theta-intel17.envs
mkdir -p build/theta.intel17-xCORE-AVX-I/shared/prod-openmp

(cd build/theta.intel17-xCORE-AVX-I/shared/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 PROD=1 OPENMP=1 libfms.a)

mkdir -p build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp

(cd build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/prod-openmp' -p MOM6 -l '-L../../shared/prod-openmp -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 PROD=1 OPENMP=1 MOM6)

```

```
source src/mkmf/templates/theta-intel17.envs
mkdir -p build/theta.intel17/shared/repro

(cd build/theta.intel17/shared/repro; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel17.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.intel17/ocean_only/repro
(cd build/theta.intel17/ocean_only/repro ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel17.mk -o '-I../../shared/repro' -p MOM6 -l '-L../../shared/repro -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 REPRO=1 MOM6)
```

```
source src/mkmf/templates/theta-intel17.envs
mkdir -p build/theta.intel17/shared/repro.xCORE-AVX-I

(cd build/theta.intel17/shared/repro.xCORE-AVX-I; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.intel17/ocean_only/repro.xCORE-AVX-I
(cd build/theta.intel17/ocean_only/repro.xCORE-AVX-I ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/repro.xCORE-AVX-I' -p MOM6 -l '-L../../shared/repro.xCORE-AVX-I -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 REPRO=1 MOM6)
```

Example of a compile line
```
ftn -Duse_libMPI -Duse_netCDF -DSPMD -Duse_LARGEFILE  -fpp -Wp,-w -I/opt/cray/pe/netcdf/4.4.1.1.3/INTEL/16.0/include -I/opt/cray/pe/hdf5/1.10.0/INTEL/15.0//include -I/opt/cray/pe/netcdf/4.4.1.1.3/INTEL/16.0/include -I/opt/cray/pe/hdf5/1.10.0/INTEL/15.0//include -fno-alias -auto -safe-cray-ptr -ftz -assume byterecl -nowarn -sox -align array64byte -i4 -real-size 64 -no-prec-div -no-prec-sqrt -O2 -debug minimal -fp-model source -qoverride-limits -g -dynamic -traceback    -c -I../../../../../src/FMS/include    ../../../../../src/FMS/exchange/xgrid.F90                                               
```

### Intel18
```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load PrgEnv-intel/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6

mkdir -p build/theta.intel18/shared/repro.xCORE-AVX-I

(cd build/theta.intel18/shared/repro.xCORE-AVX-I; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.intel18/ocean_only/repro.xCORE-AVX-I
(cd build/theta.intel18/ocean_only/repro.xCORE-AVX-I ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/repro.xCORE-AVX-I' -p MOM6 -l '-L../../shared/repro.xCORE-AVX-I -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 REPRO=1 MOM6)
```
### Intel18 with tau
```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load tau
module load PrgEnv-intel/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6

mkdir -p build/theta.intel18/shared/repro.xCORE-AVX-I.tau

(cd build/theta.intel18/shared/repro.xCORE-AVX-I.tau; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel_avx.tau.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.intel18/ocean_only/repro.xCORE-AVX-I.tau
(cd build/theta.intel18/ocean_only/repro.xCORE-AVX-I.tau ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.tau.mk -o '-I../../shared/repro.xCORE-AVX-I.tau' -p MOM6 -l '-L../../shared/repro.xCORE-AVX-I.tau -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 REPRO=1 MOM6)
```

### CCE

#### Caution: it seems like cce compiles with openmp by default!

```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load PrgEnv-cray/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6

mkdir -p build/theta.cce8/shared/repro

(cd build/theta.cce8/shared/repro; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-cce.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.cce8/ocean_only/repro
(cd build/theta.cce8/ocean_only/repro ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-cce.mk -o '-I../../shared/repro' -p MOM6 -l '-L../../shared/repro -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD' path_names ;\
make NETCDF=3 REPRO=1 MOM6)
```
### CCE with perftools
```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load PrgEnv-cray/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6
module load perftools
module unload darshan

mkdir -p build/theta.cce8/shared/repro.perftools

(cd build/theta.cce8/shared/repro.perftools; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-cce.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD -hlist=a" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.cce8/ocean_only/repro.perftools
(cd build/theta.cce8/ocean_only/repro.perftools ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-cce.mk -o '-I../../shared/repro.perftools' -p MOM6 -l '-L../../shared/repro.perftools -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -hlist=a' path_names ;\
make NETCDF=3 REPRO=1 MOM6 ; pat_build -S MOM6)

```
### CCE with perftools_lite
```
module load PrgEnv-cray/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6
module load perftools-lite
module unload darshan

mkdir -p build/theta.cce8/shared/repro.perftools_lite

(cd build/theta.cce8/shared/repro.perftools_lite; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-cce.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD -hlist=a" path_names
make NETCDF=3 REPRO=1 libfms.a)

mkdir -p build/theta.cce8/ocean_only/repro.perftools_lite
(cd build/theta.cce8/ocean_only/repro.perftools ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-cce.mk -o '-I../../shared/repro.perftools_lite' -p MOM6 -l '-L../../shared/repro.perftools_lite -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -hlist=a' path_names ;\
make NETCDF=3 REPRO=1 MOM6)

```
Should say 
INFO: creating the CrayPat-instrumented executable 'MOM6' (sample_profile) ...OK




## Run interactive

```
qsub -I -A Comp_Perf_Workshop -n 1 -t 20

cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/double_gyre
mkdir RESTART

aprun -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout

cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/benchmark
mkdir RESTART

### 1 thread

aprun -j1 -d 1 -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d1

### 2 threads

 aprun -j1 -d 2 -n 8 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n8d2

 aprun -j1 -d 2 -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d2

aprun -j1 -d 2 -n 32 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n32d2

### 4 threads
aprun -j1 -d 4 -n 8 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n8d4


```

## Threads hurt!

```
stdout.theta.intel17-xCORE-AVX-I.n8d2:Main loop     171.793977    
stdout.theta.intel17-xCORE-AVX-I.n8d4:Main loop     111.048515   
stdout.theta.intel17-xCORE-AVX-I.n8d8:Main loop      84.364873   

stdout.theta.intel17-xCORE-AVX-I.n16d1:Main loop     65.585798   
stdout.theta.intel17-xCORE-AVX-I.n16d2:Main loop    111.969817   
stdout.theta.intel17-xCORE-AVX-I.n16d4:Main loop     73.675250    
stdout.theta.intel17-xCORE-AVX-I.n16d8:Main loop     99.7  

stdout.theta.intel17-xCORE-AVX-I.n32d1:Main loop     37.449140  
stdout.theta.intel17-xCORE-AVX-I.n32d2:Main loop     77.176241   
stdout.theta.intel17-xCORE-AVX-I.n32d4:Main loop     75.316393   

stdout.theta.intel17-xCORE-AVX-I.n64d1:Main loop     21.228088   
stdout.theta.intel17-xCORE-AVX-I.n64d2:Main loop     68.104527   

stdout.theta.intel17-xCORE-AVX-I.n128d1:Main loop    13.439256 
```

## global_ALE_z

```
cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ocean_only/global_ALE/z
(cd INPUT ; wget ftp://ftp.gfdl.noaa.gov/pub/nnz/global_ALE_z_INPUT.tar.gz ; gunzip global_ALE_z_INPUT.tar.gz ; tar xvf global_ALE_z_INPUT.tar )
mkdir RESTART
 aprun -n 16 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_only/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n16d1

```
### MOM6-solo crashes unless it is compiled with -xCORE-AVX-I ! 
Here's the stack when it is not compiled with -xCORE-AVX-I :
```
forrtl: severe (154): array index out of bounds
Image              PC                Routine            Line        Source
MOM6               0000000000B89F9E  mom_shared_initia         583  MOM_shared_initialization.F90
MOM6               000000000059D06D  mom_fixed_initial         126  MOM_fixed_initialization.F90
MOM6               000000000090F0C7  mom_mp_initialize        1859  MOM.F90
MOM6               00000000004D69D4  MAIN__                    287  MOM_driver.F90
```

This switch causes the following swap in the compilation options, so it seems the model has a problem with the default -xmic-avx512 !? :

```
ifort: command line warning #10121: overriding '-xmic-avx512' with '-xCORE-AVX-I' 
```
## Study the effect of OMP threads

I removed all existing OMP directives from the code (replaced "!$OMP" with "!NOMP" in all src) and then turning them one by one to see the effect. Here are the MAX clocks (seconds) for a OMP thread runs

|                                         | Ocean  | ALE |
| ----------------------------------------|:------:| ---:|
|ALL NOMP                                 | 43.2   | 3.0 |
|EOS                                      | 43.2   | 3.0 |
|EOS+ALE (2    threads)                  | 41.9   | 1.9 |
|EOS+ALE (2x2h threads)                  | 55.7   | 1.7 |
|EOS+ALE (4    threads)                  | 40.9   | 1.1 |
|EOS+ALE (2    threads not set affinity) | 90.1   | 3.8 |
|EOS+ALE (2x2h threads not set affinity) | 153.1  |4.2  |


### We have to call set_cpu_affinity() to get anything out of threads!!
***


# Ocean-Ice runs
## Intel17

```
cd MOM6-examples
#Credits to Tom Robinson for the theta-intel_avx.mk and env.cshrc
#cp ~trobinso/warsaw/build_avx512_intel17/intel.mk.avx src/mkmf/templates/theta-intel_avx.mk
#cp ~trobinso/warsaw/build_avx512_intel17/env.cshrc src/mkmf/templates/theta-intel17.envs

source src/mkmf/templates/theta-intel17.envs
mkdir -p build/theta.intel17-xCORE-AVX-I/shared/prod-openmp

(cd build/theta.intel17-xCORE-AVX-I/shared/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 PROD=1 OPENMP=1 libfms.a)

mkdir -p build/theta.intel17-xCORE-AVX-I/ocean_ice/prod-openmp

(cd build/theta.intel17-xCORE-AVX-I/ocean_ice/prod-openmp ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/config_src/{dynamic,coupled_driver} ../../../../src/MOM6/src/{*,*/*}/ ../../../../src/{atmos_null,coupler,land_null,ice_ocean_extras,icebergs,SIS2,FMS/coupler,FMS/include}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/prod-openmp' -p MOM6 -l '-L../../shared/prod-openmp -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -Duse_AM3_physics -D_USE_LEGACY_LAND_' path_names ;\
make NETCDF=3 PROD=1 OPENMP=1 MOM6)

```
## Intel18

```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load PrgEnv-intel/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6

mkdir -p build/theta.intel18/shared/repro-openmp.xCORE-AVX-I

(cd build/theta.intel18/shared/repro-openmp.xCORE-AVX-I; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-intel_avx.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names
make NETCDF=3 REPRO=1 OPENMP=1 libfms.a)

mkdir -p build/theta.intel18/ocean_ice/repro-openmp.xCORE-AVX-I

(cd build/theta.intel18/ocean_ice/repro-openmp.xCORE-AVX-I ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/config_src/{dynamic,coupled_driver} ../../../../src/MOM6/src/{*,*/*}/ ../../../../src/{atmos_null,coupler,land_null,ice_ocean_extras,icebergs,SIS2,FMS/coupler,FMS/include}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-intel_avx.mk -o '-I../../shared/repro-openmp.xCORE-AVX-I' -p MOM6 -l '-L../../shared/repro-openmp.xCORE-AVX-I -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -Duse_AM3_physics -D_USE_LEGACY_LAND_' path_names ;\
make NETCDF=3 PROD=1 OPENMP=1 MOM6)

```

### CCE with perftools
```
module unload PrgEnv-pgi PrgEnv-intel PrgEnv-gnu PrgEnv-cray darshan
module unload cray-netcdf cray-hdf5
module load PrgEnv-cray/6.0.4
module load cray-hdf5/1.10.1.1
module load cray-netcdf/4.4.1.1.6
module load perftools
module unload darshan

mkdir -p build/theta.cce8/shared/repro-openmp.perftools

(cd build/theta.cce8/shared/repro-openmp.perftools; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf    -t ../../../../src/mkmf/templates/theta-cce.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD -hlist=a" path_names
make NETCDF=3 REPRO=1 OPENMP=1 libfms.a)

mkdir -p build/theta.cce8/ocean_ice/repro-openmp.perftools
(cd build/theta.cce8/ocean_ice/repro-openmp.perftools ; rm -f path_names; \
../../../../src/mkmf/bin/list_paths ./ ../../../../src/MOM6/config_src/{dynamic,coupled_driver} ../../../../src/MOM6/src/{*,*/*}/ ../../../../src/{atmos_null,coupler,land_null,ice_ocean_extras,icebergs,SIS2,FMS/coupler,FMS/include}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/theta-cce.mk -o '-I../../shared/repro-openmp.perftools' -p MOM6 -l '-L../../shared/repro-openmp.perftools -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -Duse_AM3_physics -D_USE_LEGACY_LAND_' path_names ;\
make NETCDF=3 REPRO=1 OPENMP=1 MOM6 ; pat_build -S MOM6)

```
Run interactive

```
qsub -I -A Comp_Perf_Workshop -n 8 -t 20


cd /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ice_ocean_SIS2/OM4_025 

aprun -j1 -d 1 -n 256 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_ice/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n256d1  ; mv ocean.stats ocean.stats.theta.intel17-xCORE-AVX-I.n256d1 ;  mv seaice.stats seaice.stats.theta.intel17-xCORE-AVX-I.n256d1


aprun -j1 -d 1 -n 512 /lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/build/theta.intel17-xCORE-AVX-I/ocean_ice/prod-openmp/MOM6 |& tee stdout.theta.intel17-xCORE-AVX-I.n512d1.2  ; mv ocean.stats ocean.stats.theta.intel17-xCORE-AVX-I.n512d1 ;  mv seaice.stats seaice.stats.theta.intel17-xCORE-AVX-I.n512d1
```

Again, OMP threads hurt the performance:

```
stdout.theta.intel17-xCORE-AVX-I.n256d1:OCN          190.192762 
stdout.theta.intel17-xCORE-AVX-I.n256d2:OCN          183.660218  
stdout.theta.intel17-xCORE-AVX-I.n512d1:OCN          101.690581 


```

Note, for this executable on theta,  answers do not match for different layouts, but they do match for the same layout with and without threads! This does not happen on gaea with Intel17 and all answers match.

I removed the -xCORE-AVX-I compiler option (so it is using -msse2 by default just as we do on gaea). But it did not resolve the answer changing issue! (n512d1 still different from n256d1)
And removing this option speeds up the model quite a bit! 

```
stdout.theta-intel17.n256d1:OCN                      134.760683
stdout.theta-intel17.n256d2:OCN                      126.531905
stdout.theta-intel17.n512d1:OCN                       74.316869  
```

For reference, the corresponding timing numbers for the same run on gaea are:
```
stdout.gaea_c4.intel17.n256d1:OCN                     49.359363  
stdout.gaea_c4.intel17.n256d2:OCN                     38.785046   
stdout.gaea_c4.intel17.n512d1:OCN                     25.152060   
```

So it seems like core-for-core, gaeac4 is ~3 times faster than theta. 

A little helper script to facilitate compiling ocean-ice:
tools/tests/build_script.csh


It's Dec. 31,2017 19:30 ET, but theta already past midnight Jan. 1, 2018 and does not accept jobs anymore:

```
 tahvilda@thetalogin6:/lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ice_ocean_SIS2/OM4_025/64x64> date
Mon Jan  1 00:28:29 UTC 2018
tahvilda@thetalogin6:/lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ice_ocean_SIS2/OM4_025/64x64> qsub runscript.64x64
Traceback (most recent call last):
  File "/opt/cobalt/ni_filters/ni-account.filter.py", line 288, in <module>
    main()
  File "/opt/cobalt/ni_filters/ni-account.filter.py", line 95, in main
    project_class = get_project_class(project, resource_name)
  File "/opt/cobalt/ni_filters/ni-account.filter.py", line 154, in get_project_class
    proj_class = allocs[0].award_t
IndexError: list index out of range
Filter /usr/bin/ni-account.filter failed
tahvilda@thetalogin6:/lus/theta-fs0/projects/Comp_Perf_Workshop/tahvilda/MOM6-examples.2017.10.19_warsaw_201710/ice_ocean_SIS2/OM4_025/64x64
```

I've been at it for the past two days and got the scaling graph for OM4_025.
Thanks fvGFS

[[images/OM4p25_theta.png]]



craypat CCE compile with -hlist=a


***

***

***

***

***
