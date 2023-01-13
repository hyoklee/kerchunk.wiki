This FAQ is based on Docker Hyrax.

# Hyrax on Docker throws 500 error. How can I fix it?

1. Copy .dmrpp and .h5 files to /tmp/dmrpp.
2. Restart the Hyrax Docker image.

# How can I generate DMR++ from Hyrax on Docker?

1. Copy local HDF5 files to `/tmp/dmrpp`.
2. Run `ls /usr/share/hyrax` from Docker Desktop terminal for Hyrax image.
3. You will see the HDF5 files from your local file. Run the script in [recipe](https://docs.opendap.org/index.php?title=DMR%2B%2B#Recipe:_Building_dmr++_files_using_a_Hyrax_docker_container.).

# Does DMR++ generator use hdf5_handler?

[Yes](https://docs.opendap.org/index.php?title=DMR%2B%2B#Recipe:_Building_dmr++_files_using_a_Hyrax_docker_container.).
However, without **-c** option in `get_dmrpp`, the `EnableCF` is **turned off** by default.
HDF5 handler has `EnableCF=True` option by default in `/etc/bes/modules/h5.conf`.
The option suppresses group hierarchy.
DMR++, created by the default `get_dmrpp` preserves the group hierarchy.

# The -c option in `get_dmrpp` throws an error. Why?

  If you use `-c /etc/bes/bes.conf` option, you will get an `unbalanced tags` error:

```console
#./write_dmrpp.sh
target_dir: /usr/share/hyrax
 Processing: /usr/share/hyrax/20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5
infile_base: 20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5
    bes_dir: /usr/share/hyrax
     Output: /usr/share/hyrax/20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.dmrpp
std::exception: At line 14: The document contained unbalanced tags.
```
