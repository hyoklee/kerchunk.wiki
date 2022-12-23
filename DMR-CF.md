DMR++ with `EnableCF=true` has extras.

# Map

**20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.cf.dmrpp**
produces `<Map>`.

```xml
         <Map name="/time"/>
         <Map name="/lat"/>
         <Map name="/lon"/>
```

# Original Name

CF-DMRPP has `origname` and `fullnamepath` attributes.

```xml
         <Attribute name="origname" type="String">
             <Value>analysis_error</Value>
         </Attribute>
         <Attribute name="fullnamepath" type="String">
             <Value>/analysis_error</Value>
```

# Attribute Value

Value has extra 0s.

```xml
<             <Value>-180.</Value>
---
>             <Value>-180.0000000</Value>
...
<             <Value>0.001</Value>
---
>             <Value>0.0010000000000000000</Value>
```
