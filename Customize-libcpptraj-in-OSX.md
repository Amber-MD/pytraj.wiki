```bash
export CC="clang --stdlib=libstdc++"
export CXX="clang++ --stdlib=libstdc++"

cd cpptraj
./configure -macAccelerate -shared clang # add more flags if you want
make libcpptraj

# go back to pytraj folder
python setup.py install
```