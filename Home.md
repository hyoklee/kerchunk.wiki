# Kerchunk Study

## Table of Contents

[Introduction](#introduction)

[Kerchunk](#kerchunk)

[DMR++](#dmr)

### Introduction

  This Wiki is for documenting the Kerchunk Study.
We studied the Kerchunk using a few sample NASA Earthdata HDF5 files.
We also studied the feasibility of interoperability with OPeNDAP Hyrax DMR++.

### Kerchunk

 Kerchunk is a derivative work based on
 [RFC 7233](https://www.rfc-editor.org/rfc/rfc7233) (2014),
 [HDF4 File Content Map Writer](https://www.slideshare.net/HDFEOS/utilizing-hdf4-file-content-maps-for-the-cloud-computing) (2016), 
 and [Cloudydap](https://github.com/OPENDAP/cloudydap/wiki) (2017).
 
 Thus, it has many similarities with OPeNDAP Hyrax DMR++ 
 that the Cloudydap project produced.
 
 Although the basic idea is same, 
 there are a few differences between them.
 The following table describes key differences.
 
| Workflow | Kerchunk | OPeNDAP |
| -------- | -------- | ------- |
| source   | HDF5/netCDF/grib/fits | HDF5    |
| language | Python	  | C/C++   |
| conversion | zarr   |	dmr++   |
| output  | json | xml |
| aggregation  | fsspec+multizarr API |	NcML |
| subchunk | Yes | n/a |

 The Kerchunk development is still active.
 It has many issues with NASA HDF5/netCDF-4 data products.
 See [Kerchunk](Kerchunk) for the details.
 
 Reading NASA data through Zarr/xarray also has many interoperability issues.
 For example, a [DataTree](https://github.com/xarray-contrib/datatree) 
 reports error in reading a NASA HDF5 data product.
 See [DataTree](DataTree) for the details.

### DMR++

  See [DMR++](DMR)




