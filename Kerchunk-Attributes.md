# _FillValue attribute is missing.

It's part of the `.zarray`, not `.zattr`.

# Precision is higher.

DMR++ truncates floating point value.

```
< /brightness_temperature_08um6:scale_factor=0.009999999776482582
---
> /brightness_temperature_08um6:scale_factor=0.009999999776
```