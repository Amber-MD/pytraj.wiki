How?
====
- remove old versions

```bash
rm -rf $AMBERHOME/lib/python2.7/site-packages/pytraj
# you might need to change to your python version
rm -rf $AMBERHOME/lib/libcpptraj.so # or libcpptraj.dylib if using osx
```

- install pytraj

Either using `conda` (prefer) or using `pip`

`conda`
```bash
amber.conda install -c ambermd pytraj==1.0.6
```

`pip`
```bash
amber.python -m pip install pytraj==1.0.6 --prefix=$AMBERHOME
```

- check

```bash
amber.python -c 'import pytraj; print(pytraj.__version__)'
```

Notes
=====

If getting `amber.python: command not found`, try with normal `python` command. Please check Amber16 manual.