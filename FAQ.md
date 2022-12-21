# Does DMR++ generator use hdf5_handler?

[Yes](https://docs.opendap.org/index.php?title=DMR%2B%2B#Recipe:_Building_dmr++_files_using_a_Hyrax_docker_container.).
However, without **-c** option in `get_dmrpp`, the `EnableCF` is **turned off** by default.
HDF5 handler has `EnableCF=True` option by default in `/etc/bes/modules/h5.conf`.
The option suppresses group hierarchy.
DMR++, created by the default `get_dmrpp` preserves the group hierarchy.


