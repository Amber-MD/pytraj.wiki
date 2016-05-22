For my note

1. install gfortran: Download and install gfortran.

    Link: https://gcc.gnu.org/wiki/GFortranBinaries#MacOS

    I chose the first link (OS X El Capitan (10.11): download gfortran 6.1)

Note: You might skip this step.


2. install pytraj with $AMBERHOME/miniconda

cd $AMBERHOME
git pull
make clean

export CC="clang -stdlib=libstdc++"
export CXX="clang++ -stdlib=libstdc++"
export AMBERLDFLAGS='-L/usr/lib/'

./configure -macAccelerate clang
cd AmberTools/src
make pytraj -j8
( cd ../test && make test.pytraj )

