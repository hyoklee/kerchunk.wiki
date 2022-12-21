# Does DMR++ generator use hdf5_handler?

No. HDF5 handler has `EnableCF=True` option by default 
and it suppresses group hierarchy.
DMR++ preserves group hierarchy.

However, according to [this](
https://docs.opendap.org/index.php?title=DMR%2B%2B#Building_dmr++_files_with_get_dmrpp),
it uses HDF5 handler setting.
