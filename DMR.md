Use Docker to generate DMR++.

Pydap has new `dap4://opendap_url` scheme.

Pydap seems completely broken for DAP4.
 
For example, reading a variable `analysed_sst` through `dap4://`hangs 
for `20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.dmrpp` dataset.
