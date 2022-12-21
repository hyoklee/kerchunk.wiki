# Does DMR++ generator use hdf5_handler?

No. HDF5 handler has `EnableCF=True` option by default 
and it suppresses group hierarchy.
DMR++ preserves group hierarchy.