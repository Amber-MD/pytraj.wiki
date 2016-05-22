For my note

1. install gfortran: Download and install gfortran.

    Link: https://gcc.gnu.org/wiki/GFortranBinaries#MacOS

    I chose the first link (OS X El Capitan (10.11): download gfortran 6.1)

Note: You might skip this step.


2. install pytraj with $AMBERHOME/miniconda

cd $AMBERHOME
git pull
make clean

# force clang to link to libstdc++ 
export CC="clang -stdlib=libstdc++"
export CXX="clang++ -stdlib=libstdc++"

# force cpptraj to link to libstdc++ in /usr/lib/libstdc++.6.dylib
# if not, it will be linked to libstdc++ distributed by gfortran package # (/usr/local/gfortran/lib/libstdc++.6.dylib)

export AMBERLDFLAGS='-L/usr/lib/'

./configure -macAccelerate clang
cd AmberTools/src
make pytraj -j8
( cd ../test && make test.pytraj )

