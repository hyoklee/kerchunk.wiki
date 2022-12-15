Zarr fails to load dataset from Kerchunk files.

# 20220524080000-STAR-L2P_GHRSST-SSTsubskin-ABI_G17-ACSPO_V2.71-v02.0-fv01.0.nc.h5.json

Typical error message: 

* /geostationary
* /crs
* /dt_analysis
* /l2p_flags
* /l3s_sst_reference
* /quality_level: ```ValueError: cannot reshape array of size 94601 into shape (1,2250,4500)```
* /satellite_zenith_angle: ```ValueError: Shuffle buffer is not an integer multiple of elementsize```
* /sea_surface_temperature: ```ValueError: Shuffle buffer is not an integer multiple of elementsize```

# ATL08

  Zarr can't read `/ancillary_data/release`:

```
ValueError: When changing to a larger dtype, 
its size must be a divisor of the total size in bytes 
of the last axis of the array.
```
