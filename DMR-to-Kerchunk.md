
![DMR2KER](https://user-images.githubusercontent.com/4994401/209001276-f0214266-2c56-4581-856e-255695ed3866.png)

# File reference

## DMR

DMR defines it at the top.
```xml
<Dataset
dmrpp:href="file:///usr/share/hyrax/filename.h5"
>
```

## Kerchunk

Individual dataset defines it in a list after .zarray name and before offset/length.
```json
"dset\/0.0.0":["filename.h5",340476109,5642]
```

# Offset/Length

## DMR

DRM defines them at the end using `dmrpp:chunks` tag inside an array type tag like `Int8`.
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

## Kerchunk

Kerchunk defines them right after the file reference.
```json
"int8_dset\/0.0.0":["filename.h5",340476109,5642]
```

# Group

## DMR

DMR uses nested XML structure.

## Kerchunk

Kerchunk flattens it with full path name.
