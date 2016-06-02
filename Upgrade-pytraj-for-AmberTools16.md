How?
====
- remove old versions

```bash
rm -rf $AMBERHOME/lib/python2.7/site-packages/pytraj # or whatever python version you are using
rm -rf $AMBERHOME/lib/libcpptraj.so # or libcpptraj.dylib if using osx
```

- install pytraj

```bash
amber.conda install -c ambermd pytraj==1.0.6
```

- check

```bash
amber.python -c 'import pytraj; print(pytraj.__version__)'
```

Notes
=====

If getting `amber.python: command not found`, try with normal `python` command. Please check Amber16 manual.