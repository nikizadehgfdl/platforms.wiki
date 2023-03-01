# How to install nvhpc via Spack on a cloud resource
This is the process I followed to install Nvidia's nvhpc package on an AWS cloud platform.

Use /contrib for installing spack and packages. Do not use $HOME as it is wiped out every time the cloud resource is booted up
```
cd /contrib/$USER  

git clone --depth=100 --branch=releases/v0.19 https://github.com/spack/spack.git

. /contrib/$USER/spack/share/spack/setup-env.sh

export SPACK_USER_CONFIG_PATH=/contrib/$USER/.spack   #otherwise $HOME/.spack will be used

spack compiler find

spack compiler list
```
``  ==> Available compilers``
  ``-- intel centos7-any --------------------------------------------``
  ``intel@2022.1.2  intel@2021.3.0  intel@2020.2  intel@2020  intel@19.0.5.281  intel@18.0.5.274``

As you see it did not find gcc compiler even though the modules exist (probably due to a name mismatch between module "gnu" and compiler "gcc") . So we have to add it manually.

```
spack config edit compilers
```
This brings up a vi editor. Append the following to the end:
```
- compiler:
    spec: gcc@9.2.0
    paths:
      cc: gcc
      cxx: g++
      f77: gfortran
      fc: gfortran
    flags: {}
    operating_system: centos7
    target: any
    modules: 
     - gnu/9.2.0
    environment: {}
    extra_rpaths: []
```

Now gcc is listed

```
spack compiler list
```
`==> Available compilers`
`-- gcc centos7-any ----------------------------------------------`
`gcc@9.2.0`
`-- intel centos7-any --------------------------------------------`
`intel@2022.1.2  intel@2021.3.0  intel@2020.2  intel@2020  intel@19.0.5.281  intel@18.0.5.274`

Load the gnu module.
```
module load gnu/9.2.0 
```
Install nvhpcs. It might take up to two hours. I think most of the time is spent in tar/transfer to /contrib  (25G in this case), which must be a very slow/remote filesystem.
```
spack install nvhpc%gcc@9.2.0
```
```
Output
==> Bootstrapping clingo from pre-built binaries
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.4/build_cache/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-prqkzynv2nwko5mktitebgkeumuxkveu.spec.json
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.4/build_cache/linux-centos7-x86_64/gcc-10.2.1/clingo-bootstrap-spack/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-prqkzynv2nwko5mktitebgkeumuxkveu.spack
==> Installing "clingo-bootstrap@spack%gcc@10.2.1~docs~ipo+python+static_libstdcpp build_type=Release arch=linux-centos7-x86_64" from a buildcache
==> Installing nvhpc-22.9-lk2cmoomg5efwuay6uzjx3ftz3hzlvtk
==> No binary for nvhpc-22.9-lk2cmoomg5efwuay6uzjx3ftz3hzlvtk found: installing from source
==> Using cached archive: /contrib/Niki.Zadeh/spack/var/spack/cache/_source-cache/archive/ae/aebfeb826ace3dabf9699f72390ca0340f8789a8ef6fe4032e3c7b794f073ea3.tar.gz
==> No patches needed for nvhpc
==> nvhpc: Executing phase: 'install'
==> nvhpc: Successfully installed nvhpc-22.9-lk2cmoomg5efwuay6uzjx3ftz3hzlvtk
  Fetch: 28.41s.  Build: 1h 28m 40.17s.  Total: 1h 29m 8.58s.
[+] /contrib/Niki.Zadeh/spack/opt/spack/cray-centos7-x86_64/gcc-9.2.0/nvhpc-22.9-lk2cmoomg5efwuay6uzjx3ftz3hzlvtk

$ du -hs /contrib/Niki.Zadeh/spack/
25G     /contrib/Niki.Zadeh/spack/

$ ls /contrib/Niki.Zadeh/spack/opt/spack/cray-centos7-x86_64/gcc-9.2.0/nvhpc-22.9-lk2cmoomg5efwuay6uzjx3ftz3hzlvtk/Linux_x86_64/22.9/compilers/bin/compute-sanitizer  localrc       makelocalrc  nvaccelerror  nvc++    nvcudainit  nvfortran         nvprof   nvzip         pgc++    pgcudainit  pgf95      pgsize   rcfiles
cuda-gdb           localrc.bak   ncu          nvaccelinfo   nvcc     nvdecode    nv-nsight-cu-cli  nvsize   pgaccelerror  pgcc     pgf77       pgfortran  pgunzip  tools
cuda-memcheck      localrc-lock  nsys         nvc           nvcpuid  nvextract   nvprepro          nvunzip  pgaccelinfo   pgcpuid  pgf90       pgprepro   pgzip
```

### Adding the installation to an user environment
```
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env create myproject
==> Created environment 'myproject' in /contrib/Niki.Zadeh/spack/var/spack/environments/myproject
==> You can activate this environment with:
==>   spack env activate myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env list
==> 1 environments
    myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env activate myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack find
==> In environment myproject
==> No root specs
==> 0 installed packages
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env status
==> In environment myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack add nvhpc
==> Adding nvhpc to environment myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack find
==> In environment myproject
==> Root specs
nvhpc

==> 0 installed packages
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack install
==> Concretized nvhpc
[+]  lk2cmoo  nvhpc@22.9%gcc@9.2.0+blas+lapack~mpi build_system=generic install_type=single arch=cray-centos7-x86_64

==> Installing environment myproject
==> All of the packages are already installed
==> Updating view at /contrib/Niki.Zadeh/spack/var/spack/environments/myproject/.spack-env/view
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack find
==> In environment myproject
==> Root specs
nvhpc

==> Installed packages
-- cray-centos7-x86_64 / gcc@9.2.0 ------------------------------
nvhpc@22.9
==> 1 installed package
```
So, now we should be able to use the nvhpc compiler, right?
```
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env activate myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ spack env status
==> In environment myproject
[Niki.Zadeh@cadiscretionarygpu-8 ~]$ which nvcc
/contrib/Niki.Zadeh/spack/var/spack/environments/myproject/.spack-env/view/Linux_x86_64/22.9/compilers/bin/nvcc
[Niki.Zadeh@cadiscretionarygpu-8 Niki.Zadeh]$ \rm a.out; nvcc hello.c;./a.out 
Hello, World!
```

```
nvaccelinfo 

```