Use the following command to test Zarr.
```console
$ ncdump -h "file://$PWD/ATL08n.zarr#mode=nczarr"    
```

The above command throws `Segmentation fault 11` for the flattened ATL08
that Hyrax **fileout_netcdf** generated.

Use the following command to generate Zarr from CDL.
```console
$ ncgen -4 -o "file://zarr#mode=nczarr,file" feb.cdl
```
The output file will be `zarr/`.

# ATL08

ncgen fails.

```console
$ ncgen -4 -o "file://zarr#mode=nczarr" ATL08_20181014084920_02400109_003_01.cdl 
ncgen: NetCDF: Invalid dimension size
	(/Users/runner/miniforge3/conda-bld/libnetcdf_1630368167464/work/ncgen/genbin.c:genbin_netcdf:103)
```
# SMAP

ncgen fails.

```console
$ ncgen -4 -o "file://zarr#mode=nczarr" SMAP_L3_SM_P_20150406_R14010_001.cdl 
ncgen: NetCDF: NCZarr error
	(/Users/runner/miniforge3/conda-bld/libnetcdf_1630368167464/work/ncgen/genbin.c:genbin_netcdf:167)
```
