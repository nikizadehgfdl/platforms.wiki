cd /contrib/nikizadeh
git clone --depth=100 --branch=releases/v0.19 https://github.com/spack/spack.git
. spack/share/spack/setup-env.sh

spack compiler list
``  ==> Available compilers``
  ``-- intel centos7-any --------------------------------------------``
  ``intel@2022.1.2  intel@2021.3.0  intel@2020.2  intel@2020  intel@19.0.5.281  intel@18.0.5.274``

spack compiler find

_  did not find gcc_
_So we add gcc/9.2.0 manually_

module load gcc/9.2.0 

spack config edit compilers

_  Added_
  _- compiler:_
    _spec: gcc@9.2.0_
    _paths:_
      _cc: gcc_
      _cxx: g++_
      _f77: gfortran_
      _fc: gfortran_
    _flags: {}_
    _operating_system: centos7_
    _target: any_
    _modules: _
    _- gnu/9.2.0_
    _environment: {}_
    _extra_rpaths: []_
spack compiler list
`==> Available compilers`
`-- gcc centos7-any ----------------------------------------------`
`gcc@9.2.0`
`-- intel centos7-any --------------------------------------------`
`intel@2022.1.2  intel@2021.3.0  intel@2020.2  intel@2020  intel@19.0.5.281  intel@18.0.5.274`

spack install nvhpc
