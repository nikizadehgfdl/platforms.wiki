This is on theia

#Get the codes

cd /scratch4/GFDL/gfdlscr/Niki.Zadeh

git clone -b dev/gfdl/2018.04.11 --recursive https://github.com/NOAA-GFDL/MOM6-examples.git MOM6-examples_2018.04.11

git clone https://github.com/nikizadehgfdl/platforms.git myplatformtools

#Build
cd /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11

#vi /scratch4/GFDL/gfdlscr/Niki.Zadeh/myplatformtools/mom6/linux-build.csh
#set machine_name = "theia"    
#set platform = "intel18_avx1" 
#set target = "prod"

/scratch4/GFDL/gfdlscr/Niki.Zadeh/myplatformtools/mom6/linux-build.csh

#Get data
cd /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11/ocean_only/global_ALE/z/INPUT
#\rm /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11/ocean_only/global_ALE/z/INPUT/*
wget ftp://ftp.gfdl.noaa.gov/pub/nnz/global_ALE_z_INPUT.tar.gz
tar zxvf global_ALE_z_INPUT.tar.gz

#Run
#Get interactive session
qsub -I -X -l nodes=2,walltime=1:00:00 -A gfdlport

source /scratch4/GFDL/gfdlscr/Niki.Zadeh/myplatformtools/mom6/theia/intel18_avx1.env

cd /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11/ocean_only/global_ALE/z

mkdir RESTART

#edit input.nml change  domains_stack_size = 1000000

mpiexec.hydra -n 8 /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11/build/theia-intel18_avx1/ocean_only/prod/MOM6 | & tee stdout.theia-intel18_avx1.prod.n8

The following hangs

mpiexec.hydra -n 24 -env I_MPI_PIN_PROCESSOR_LIST allcores:grain=1,shift=1 /scratch4/GFDL/gfdlscr/Niki.Zadeh/MOM6-examples_2018.04.11/build/theia-intel18_avx1/ocean_only/prod-openmp/MOM6 | & tee stdout.theia-intel18_avx1.prod-openmp.n24  
