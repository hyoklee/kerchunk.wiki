
![KER2DMR](https://user-images.githubusercontent.com/4994401/209191638-4b8b20b6-5d6a-4091-bc73-022795b04168.png)

# File Reference

If there's no dataset in an HDF5 file, 
Kerchunk has no `.zarray`.
Thus, you can't obtain the referenced file name from Kerchunk
because `.zarray` is the only place that has the input file name.
DMR++ always requires a file name.

## Conversion Algorithm
* If `.zarray` is available, use the reference file name for `<Dataset>`.
Otherwise, use the JSON file name for `<Dataset>`.
* Throw error if `.zarray` specifies unsupported file format or protocol.

# Group

Both do not have the notion of root group.

## Conversion Algorithm

* For each `.zgroup`, split by '/' character and build XML tree.
* Replace space character ` ` with `_`.
* Remove group hierarchy if `EnableCF` option is true.
  * Add `fullnamepath` attribute under the dataset.

# Dimension

Kerchunk doesn't have the notion of DMR++ `<Dimension>`.
The `shape` of `.zarray` is independent from `_ARRAY_DIMENSIONS` attributes.

The content of`<Dimension>` doesn't have to match `<Dim>`.
`<Dim>` starts with `/`, `<Dimension>` does not.
`EnableCF` option doesn't matter.

## Conversion Algorithm

* Check `_ARRAY_DIMESIONS` list has members.
  Check their order, names, and sizes match `.zarray` shape.
  Build `<Dimension>` entries if they are coherent and not `phony`.
* Generate `<Dim>` from `_ARRAY_DIMENSIONS`.

# Dataset

Collect all chunk offset/length from `.zarray`s of same name.

Combine compressor and filters into one.
* `"compressor\":{\"id\":\"zlib\",\"level\":7}` maps to 
`<dmrpp:chunks compressionType="deflate"`
* `\"filters\":[{\"elementsize\":2,\"id\":\"shuffle\"}]` maps to 
`<dmrpp:chunks compressionType="shuffle"`
If the values are `null`, don't map.

`"fill_value":null` maps to a default smallest value. E.g.,`<dmrpp:chunks fillValue="-2147483647"`.

You can't get offset/length information from `"time\/0":"base64:kLNIKA=="` in [20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.json](https://github.com/hyoklee/kerchunk/blob/main/data/20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.json). [zdset.py](https://github.com/hyoklee/kerchunk/blob/main/zdset.py) reports 
```
/time
[675853200]
```
The [inline_threshold](https://github.com/fsspec/kerchunk/blob/main/kerchunk/hdf.py#L51) must be 0.


## Conversion Algorithm

* Find a matching Group in the XML tree based on the `.zarray` name.
* Use `dtype` to create one of array tag (e.g., `<Int8>`).
* Map `fill_value` to `<Array>`.
* Add `<dmrpp:chunks>` children from the collection.
* Ignore `elementsize` in `filters`. (I think value 2 is a bug since there is only 1.)
* Ignore `level` for `zlib` in `compressor`.
* Ignore numbers after `|S` for string `dtype`.
* `<String>` dataset fill value must be `<dmrpp:chunks fillValue="unsupported-string">`
* Change special characters in `.zarray` name to `_` if `EnableCF` option is true.

# Attribute

Kerchunk has no type information for attribute value.
DMR++ requires type.

## Conversion Algorithm

* Infer type from attribute value(s). 
  * Use the largest possible type. (e.g., `Int64` and `Float64`)
* Put them under specific group or dataset XML tag.
* Generate full `Core/StructMetadata` content if `EnableCF` option is true.
* Handle escape character: E.g., `\\\"Final\\\"` to `&quot;`
* For provenance, add an optional attribute similar to `build_dmrpp_metadata`:
```
    <Attribute name="kerchunk_to_dmrpp_metadata" type="Container">
        <Attribute name="kerchunk_to_dmrpp" type="String">
            <Value>0.0.1</Value>
        </Attribute>
   </Attribute>
```
