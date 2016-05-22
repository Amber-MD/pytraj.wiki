For my note

# Install gfortran

Download and install gfortran.

[https://gcc.gnu.org/wiki/GFortranBinaries#MacOS](https://gcc.gnu.org/wiki/GFortranBinaries#MacOS)

I chose the first link (OS X El Capitan (10.11): download gfortran 6.1)

# Install pytraj with $AMBERHOME/miniconda

```bash
cd $AMBERHOME
git pull
make clean

export CC="clang -stdlib=libstdc++"
export CXX="clang++ -stdlib=libstdc++"
export AMBERLDFLAGS='-L/usr/lib/'

# edit AmberTools/src/cpptraj/src/Makefile_at to 
# add $(AMBERLDFLAGS) to libcpptraj build

#  $(LIBDIR)/libcpptraj$(SHARED_SUFFIX): $(OBJECTS) pub_fft.o $(EXTERNAL_LIBS)
#        $(CXX) $(MAKE_SHARED) $(WARNFLAGS) $(LDFLAGS) -o $@ $(OBJECTS) pub_fft.o \
# -      -L$(LIBDIR) $(NETCDFLIB) $(ZLIB) $(BZLIB) $(FLIBS_PTRAJ) $(READLINE)
# +      $(AMBERLDFLAGS) -L$(LIBDIR) $(NETCDFLIB) $(ZLIB) $(BZLIB) $(FLIBS_PTRAJ) $(READLINE)

./configure -macAccelerate -noemil clang
make install

# if you only want to test pytraj
# cd AmberTools/src
# make pytraj -j8
# ( cd ../test && make test.pytraj )
```