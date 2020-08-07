In `h5pp` compression can be enabled on chunked datasets (i.e. with layout H5D_CHUNKED) if the underlying HDF5 C library was built with zlib support. 

```c++
h5pp::checkIfCompressionIsAvailable();  // True if your installation of HDF5 has zlib support 
```

### Setting a default compression level
The following functions can be used to check the compression level or to set a default level:

```c++
h5pp::File file(...);                   // Initialize a file
file.setCompressionLevel(3);            // 0 to 9: 0 to disable compression, 9 for maximum compression
file.getCompressionLevel();             // Gets the current default compression level for chunked datasets 
```
After setting the compression level to 3 a new H5D_CHUNKED dataset can be written simply as:

```c++
file.writeDataset(data, "dsetName", H5D_CHUNKED, 3);
```

### Setting compression level manually

The compression level can be set independenly for each new dataset, by passing a number 0-9 as the last argument to any `writeDataset` call. Consider the full (tedious) signature:

```c++
file.writeDataset(data, "dsetName", H5D_CHUNKED,std::nullopt, std::nullopt, std::nullopt,std::nullopt, std::nullopt, 3);
```

Here the last argument sets compression level "3". The fields with `std::nullopt` are determined automatically by ´h5pp´ but can be used to specify dimensions for the given data, the dataset dimensions, maximum dimensions and chunk dimensions.

One can use a slightly less verbose signature: 

```c++
file.writeDataset_chunked(data, "dsetName", std::nullopt,std::nullopt,std::nullopt,std::nullopt, 3);
```

or indeed the most compact form specifically made for compressed datasets

```c++
file.writeDataset_compressed(data, "dsetName", 3);
```
where details as dimensions and layout (H5D_CHUNKED) are set automatically.


