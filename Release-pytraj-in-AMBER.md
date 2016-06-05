Release branch
==============

In the release branch, `pytraj` does not use Cython to compile its code, so there are no `cpp` files.
Our initial idea is to not include cpp files in git repo to avoid divergence from master branch.

You need to explicitly do that by following:

```bash
cd $AMBERHOME
git checkout amber16-with-patches
AmberTools/src/pytraj/devtools/mkrelease --amber

# then do your regular install
```

Release AmberTools
==================
```bash
cd $AMBERHOME
bash mkrelease_at 
# pytraj files will be cythonized during this process. 
# ISRELEASE will be changed from `False` to `True`
# users do not need Cython to install pytraj
# cythonized (cpp) file will be included in AmberTools*tar file 
# but they are not kept track in git repo
```

**updated**: make sure to add cythonized cpp files to git repo of amber{number}-with-patches branch