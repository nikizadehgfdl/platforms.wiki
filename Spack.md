# How to install nvhpc via Spack on a cloud resource

Use /contrib for spack. Do not use $HOME as it is wiped out every time the cloud resource is booted up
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
Install nvhpcs. It might take up to one hour. I think most of the time is spent in tar/transfer to /contrib, which must be a very slow/remote filesystem.
```
spack install nvhpc%gcc@9.2.0
```