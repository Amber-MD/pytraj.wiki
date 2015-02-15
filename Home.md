Welcome to the pytraj wiki!

# Install
## 1. Fresh install with pre-shipped cpptraj development version- following those steps (estimated ~20 minutes)
* check the newest version in this link: [https://github.com/pytraj/pytraj/releases/](https://github.com/pytraj/pytraj/releases/)
* `wget https://github.com/pytraj/pytraj/archive/0.1.beta.8.tar.gz`
* `tar -xf 0.1.beta.8.tar.gz`
* `cd pytraj-0.1.beta.8`
* `python setup.py install`
* Done
* Simple test: python -c 'import pytraj as pt; pt.run_tests()'

> Note: Possible failure: can not find netcdf.h file. Make sure to install netcdeflib or specify its include path

## 2. Using pip
Not yet supported

## 3. Using conda
Not yet

## 4. run small test after installing
python -c 'import pytraj as pt; pt.run_tests()'

if you install via github, you will get full test runs
* `cd tests`
* python ./RunAllAndFindFailure.py

Possible errors:
> 1. "ImportError: libcpptraj.so: cannot open shared object file: No such file or directory"

> > you need to add libcpptraj.so to LD_LIBRARY_PATH