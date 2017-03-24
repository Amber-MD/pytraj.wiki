**OUTDATED**

- create git release tag (e.g `v1.0.7`)

- build binary
```
git clone https://github.com/hainm/build_pytraj
cd build_pytraj
source build_pip.sh
# upload gz file to hainm
source build_conda.sh
```

adjust to your need.

- upload

```bash
# pypi
twine upload ...

# anaconda
anaconda upload ... --user ambermd
```