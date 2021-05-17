This package provides support for the SCALE service. The SCALE service allows an ACNET client to convert raw buffers to and from scaled data using a device's scaling configuration.

## API Reference

### Functions

**`convert_data(con, drf, data, node=None)`** - async function

Converts data based on the specified request. ___con___ is an `acsys.Connection` object. ___node___, if `None`, will search for an available node running the SCALE service. If ___node___ is a string, it should be the name of an ACNET node running the SCALE service. ___drf___ is the DRF request and determines how the data is to be converted. ___data___ holds the data to be converted.

If the DRF string specifies ".RAW", the function expects ___data___ to have scaled data which will be converted and returned as a binary buffer. Otherwise ___data___ is expected to be a binary buffer which will get converted and returned as scaled data.

If the DRF string specifies a slice of an array device, ___data___ should be either an array of floating point (when converting to `.RAW`) or a binary buffer of the appropriate size (when scaling to an array of floating point values.)

**`find_service(con, node=None)`** - async function

Searches for an available SCALE service. ___con___ is an `acsys.Connection` object. ___node___, if `None`, will search for an available node running the SCALE service. If ___node___ is a string, it should be the name of an ACNET node. This function will verify that a SCALE service is running.

This function returns a string representing an ACNET node running the SCALE service. If no service was found, `None` is returned.

This function is provided for completeness but doesn't need to be called since `convert_data` calls it internally.
