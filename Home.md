Welcome to the kerchunk wiki!

# DataTree

Kerchunk has explicit size for string.
```
bash-3.2$ diff dt.txt ker.txt 
40,42c40,42
<  │   ├── control (1,) object
<  │   ├── data_end_utc (1,) object
<  │   ├── data_start_utc (1,) object
---
>  │   ├── control (1,) |S100000
>  │   ├── data_end_utc (1,) |S27
>  │   ├── data_start_utc (1,) |S27
51,52c51,52
<  │   ├── granule_end_utc (1,) object
<  │   ├── granule_start_utc (1,) object
---
>  │   ├── granule_end_utc (1,) |S27
>  │   ├── granule_start_utc (1,) |S27
114c114
<  │   ├── release (1,) object
---
>  │   ├── release (1,) |S80
123c123
<  │   └── version (1,) object
---
>  │   └── version (1,) |S80
```