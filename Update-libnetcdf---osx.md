```bash
install_name_tool -change /usr/local/opt/netcdf/lib/libnetcdf.7.dylib \
~/miniconda/lib/libnetcdf.7.dylib libcpptraj.dylib 
```