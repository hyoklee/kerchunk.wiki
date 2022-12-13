Use the following to test the latest.

`python -m pip install git+https://github.com/zarr-developers/zarr-python.git`

It cannot create Zarr file using DataTree from Kerchunk reference file.

```
File "/Users/hyoklee/miniconda3/lib/python3.9/site-packages/zarr/core.py", line 1888, in _process_chunk
    chunk = ensure_ndarray_like(cdata).view(self._dtype)
ValueError: When changing to a larger dtype, its size must be a divisor of the total size in bytes of the last axis of the array.
```
