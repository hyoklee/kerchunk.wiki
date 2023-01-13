
![DMR2KER](https://user-images.githubusercontent.com/4994401/209001276-f0214266-2c56-4581-856e-255695ed3866.png)

# File reference

## DMR++

DMR++ defines it at the top.
```xml
<Dataset
dmrpp:href="file:///usr/share/hyrax/filename.h5"
>
```

## Kerchunk

Individual dataset defines it in a list after `.zarray` name and before offset/length.
```json
"dset\/0.0.0":["filename.h5",340476109,5642]
```
## Conversion Algorithm

* Store `href` value.
* Use the value for `zarray`. 

# Group

## DMR++

DMR++ uses nested XML structure.

## Kerchunk

Kerchunk flattens it with full path name.

## Conversion Algorithm

* Keep track of parent group names.
* Concatenate them using `\/`.
* Use the concatenated value as `.zgroup` prefix.

# Dimension

## DMR++

DMR++ can have `Dimension` under group.
```xml
            <Group name="ColumnAmountNO2">
                <Dimension name="nXtrack" size="60"/>
                <Dimension name="nTimes" size="1644"/>
                <Dimension name="nPolynomial" size="6"/>
                <Dimension name="nTimesSmallPixel" size="10"/>
                <Dimension name="nSmallPixelPointer" size="2"/>
                <Dimension name="nSWLevels" size="35"/>
                <Dimension name="Unlimited" size="18446744073709551615"/>
```
There is no corresponding 1-D dataset under `EnableCF=False`.

The `Unlimited` is useless. No dataset uses it.

`Dim` name has full path.  
```
                    <Int16 name="CloudFractionStd">
                        <Dim name="/HDFEOS/SWATHS/ColumnAmountNO2/nTimes"/>
                        <Dim name="/HDFEOS/SWATHS/ColumnAmountNO2/nXtrack"/>
```

`EnableCF=true` shortens it but it still has `/` at the beginning.
```
        <Dim name="/nTimes"/>
```
## Kerchunk

Kerchunk doesn't have `Unlimited` dimension.

Kerchunk uses `phony_dim_`*x*.
```
"HDFEOS\/SWATHS\/ColumnAmountNO2\/Data Fields\/Cloud\
FractionStd\/.zattrs":"{\"MissingValue\":-32767,\"Offset\":0.0,\"ScaleFactor\":0.00\
1,\"Title\":\"Effective cloud fraction precision\",\"UniqueFieldDefinition\":\"OMI-\
Specific\",\"Units\":\"NoUnits\",\"_ARRAY_DIMENSIONS\":[\"phony_dim_0\",\"phony_dim\
_1\"]}"
```

## Conversion Algorithm

* Ignore useless `Dimension`s.
  * Or preserve them as attributes under `zgroup`.
* Drop path name from `Dim` and match `Dimension` to get `Dim`'s size.
 
# Dataset

## Offset/Length

### DMR++

DMR++ defines them at the end using `dmrpp:chunks` tag 
inside an array type tag like `Int8`.

```xml
<Int8 name="int8_dset">
  <Dim></Dim>
  <Attribute></Attribute>
                <dmrpp:chunks compressionType="shuffle deflate" fillValue="0" byteOrder="LE">
                    <dmrpp:chunkDimensionSizes>10000</dmrpp:chunkDimensionSizes>
                    <dmrpp:chunk offset="289148" nBytes="137" chunkPositionInArray="[0]"/>
                </dmrpp:chunks>
</Int8>
```

### Kerchunk

Kerchunk defines them right after the file reference.
```json
"int8_dset\/0.0.0":["filename.h5",340476109,5642]
```

Kerchunk has `base64:` [value](https://github.com/fsspec/kerchunk/blob/main/kerchunk/hdf.py#L130) for shape `[0]` dataset.
```
"ancillary_data\/atlas_sdp_gps_epoch\/0":"base64:AACAJA\/d0UE="
```

## Chunking

### DMR++

Chunk position increases by array index.
```xml
        <dmrpp:chunks compressionType="shuffle deflate" fillValue="-32768" byteOrder="LE">
            <dmrpp:chunkDimensionSizes>1 1023 2047</dmrpp:chunkDimensionSizes>
            <dmrpp:chunk offset="40762" nBytes="4083" chunkPositionInArray="[0,0,0]"/>
            <dmrpp:chunk offset="44845" nBytes="4083" chunkPositionInArray="[0,0,2047]"/>
            <dmrpp:chunk offset="48928" nBytes="4083" chunkPositionInArray="[0,0,4094]"/>
...
            <dmrpp:chunk offset="347387114" nBytes="11113" chunkPositionInArray="[0,17391,34799]"/>
```

### Kerchunk

It repeats dataset name and file reference.
Chunk position increases by 1.
```json
"analysed_sst\/0.0.0":["20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5",40762,4083],
"analysed_sst\/0.0.1":["20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5",44845,4083],
"analysed_sst\/0.0.2":["20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5",48928,4083],
"analysed_sst\/0.0.3":["20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5",53011,4083],
...
"analysed_sst\/0.17.17":["20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5",347387114,11113]
```

## Compact

Compact dataset needs special attention.
DMR++ encodes the value in base64.

### DMR++

The `ancillary_data/version` in ATL08 has 
[base64-encoded](https://www.base64decode.org) value.
`fillValue` is `unsupported-string`.

```
            <dmrpp:chunks fillValue="unsupported-string"/>
            <dmrpp:compact>MDEgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICA=</dmrpp:compact>
            <dmrpp:FixedLengthStringArray string_length="80" pad="null_pad"/>
```

HDF5 handler returns the correct value.
```
Dataset: ATL08_20181014084920_02400109_003_01.h5
/ancillary_data_version, "01                                                                              "
```

The `fillValue` is 0 for numerical type.
```xml
    <Int32 name="ancillary_data_end_rgt">
        <Dim name="/FakeDim0"/>
        <dmrpp:chunks fillValue="0"/>
        <dmrpp:compact>8AAAAA==</dmrpp:compact>
    </Int32>
```

### Kerchunk

Kerchunk has value `1`. Both HDFView and h5dump report `01`.

```
"ancillary_data\/version\/0":"1"
```

The `/ancillary_data/release` has value `3`. h5dump reports `003`.
```
"ancillary_data\/release\/.zarray":"{\"chunks\":[1],\"compressor\":null,\"dtype\":\"|S80\",\"fill_value\":null,\"filters\":null,\"order\":\"C\",\"shape\":[1],\"zarr_format\":2}","ancillary_data\/release\/0":"3"
```

`fill_value` is `null`.

```json
"ancillary_data\/end_rgt\/.zarray":"{\"chunks\":[1],\"compressor\":null,\"dtype\":\"<i4\",\"fill_value\":null,\"filters\":null,\"order\":\"C\",\"shape\":[1],\"zarr_format\":2}","ancillary_data\/end_rgt\/0":"base64:8AAAAA=="
"ancillary_data\/start_delta_time\/.zarray":"{\"chunks\":[1],\"compressor\":null,\"dtype\":\"<f8\",\"fill_value\":null,\"filters\":null,\"order\":\"C\",\"shape\":[1],\"zarr_format\":2}","ancillary_data\/start_delta_time\/0":"base64:wN6tkZeYd0E="
```

## Conversion Algorithm

Divide `chunkPositionInArray` by 
`<dmrpp:chunkDimensionSizes>1 1023 2047</dmrpp:chunkDimensionSizes>`.
Add an option to put values directly for small chunks. 
(This will require reading HDF5 file from DMR++.)

## Questions

* Is DMR++ `unsupported-string` equal to Kerchunk `null` always?
* Is Kerchunk `order:C` required for `<dmrpp:compact>`?
  * Cf. `<dmrpp:chunks fillValue="0" byteOrder="LE">`
  * Kerchunk can drop this in the future like DMR++ did.
  
# Attribute

## DMR++

`_FillValue` is attribute.

Dimension has its own XML tag.

DMR++ generates extra `build_dmrpp_metadata` attribute.
This attribute can set a strategy for Kerchunk conversion program
when`EnableCF` is `true` (e.g., `<Dimension>` and `<Map>` processing).

## Kerchunk

`fill_value` is property of `.zarray`.

```json
"analysed_sst\/.zarray":"{\"chunks\":[1,1023,2047],\"compressor\":{\"id\":\"zlib\",\"level\":7},\"dtype\":\"<i2\",\"fill_value\":-32768,\"filters\":[{\"elementsize\":2,\"id\":\"shuffle\"}],\"order\":\"C\",\"shape\":[1,17999,36000],\"zarr_format\":2}"
```

Dimensions are attributes.
```json
"analysed_sst\/.zattrs":"{\"_ARRAY_DIMENSIONS\":[\"time\",\"lat\",\"lon\"]"
```

## Conversion Algorithm

* Remove `build_dmrpp_metadata` attribute.
  * Or flatten it and keep it as a top-level `.zattrs` if provenance matters.
* Collect `<Dim>` tag and store it as a list.
* Convert value in `<Value>` into numbers if converter uses Python list.
