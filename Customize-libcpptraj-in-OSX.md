Easiest: pytraj takes care
---------------------------
```bash
git clone https://github.com/amber-md/pytraj
cd pytraj
python setup.py install
```

A bit harder: you do it yourself
--------------------------------
```bash
git clone https://github.com/amber-md/pytraj
cd pytraj

git clone https://github.com/amber-md/cpptraj

export CC="clang --stdlib=libstdc++"
export CXX="clang++ --stdlib=libstdc++"

cd cpptraj
./configure -macAccelerate -shared -noarpack clang # add more flags if you want
make libcpptraj

cd ..
# go back to pytraj folder
python setup.py install
```