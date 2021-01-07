
### Default compression level

Datasets with `H5D_CHUNKED` layout can be compressed if the underlying HDF5 C library was built with `zlib` support. Use these
functions to set or check the compression level:

```c++
    h5pp::checkIfCompressionIsAvailable();  // True if your installation of HDF5 has zlib support 
    file.getCompressionLevel();             // Gets the current compression level
    file.setCompressionLevel(3);            // 0 to 9: 0 to disable compression, 9 for maximum compression. Recommended is 2 to 5
```

After setting the default compression level to 3 any new `H5D_CHUNKED` dataset will be compressed:

```c++
file.writeDataset(data, "dsetName", H5D_CHUNKED);
```

### Using the full signature of `writeDataset`
Otherwise the compression level can be specified individually as the last argument to `writeDataset`

```c++
file.writeDataset(data, "dsetName", H5D_CHUNKED, std::nullopt, std::nullopt, std::nullopt, std::nullopt, std::nullopt, 3);
```

Here the last argument sets compression level "3". The fields with `std::nullopt` are determined automatically by `h5pp` but can be used to specify dimensions for the given data, the dataset dimensions, maximum dimensions and chunk dimensions.

### Using `writeDataset_chunked`
A slightly less verbose signature to achieve the same effect: 

```c++
file.writeDataset_chunked(data, "dsetName", std::nullopt,std::nullopt,std::nullopt,std::nullopt, 3);
```

### Using `writeDataset_compressed`
... or indeed the most compact form specifically made for compressed datasets

```c++
file.writeDataset_compressed(data, "dsetName", 3);
```
where details as dimensions and layout (H5D_CHUNKED) are determined automatically by `h5pp`.


