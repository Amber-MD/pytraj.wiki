```bash
export CC="clang --stdlib=libstdc++"
export CXX="clang++ --stdlib=libstdc++"

cd cpptraj
./configure -macAccelerate -shared clang
make libcpptraj

# go back to pytraj folder
python setup.py install
```