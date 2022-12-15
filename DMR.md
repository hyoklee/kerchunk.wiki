Use Docker to generate DMR++.

# Pydap and DAP4
Pydap has new `dap4://opendap_url` scheme.

Pydap seems completely broken for DAP4.
 
For example, reading a variable `analysed_sst` through `dap4://`hangs 
for `20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.dmrpp` dataset.
The variable has 1x17999x36000 shape. 
Hyrax produces 4.5G CVS without any issue although it takes 10+ minutes.

## AMSR_2_L3_DailySnow_P00_20160831.he5.h5.dmrpp

```Failed to locate resource: /AMSR_2_L3_DailySnow_P00_20160831.he5.dmrpp.dmr```

```File "/Users/hyoklee/miniconda3/lib/python3.9/site-packages/pydap/handlers/dap.py", line 203, in safe_dmr_and_data
    dmr = dmr[4:] + b'</Dataset>'
UnboundLocalError: local variable 'dmr' referenced before assignment```


# Pydap and DAP2

Pydap can't handle 3D dataset with unlimited dimension `analysed_sst`.

```ValueError: buffer size must be a multiple of element size```
