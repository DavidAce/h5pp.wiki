Reading from file works similarly with `readDataset`, with the only exception that you need to provide a container of the correct type.

```c++
    #include <h5pp/h5pp.h>
    
    int main() {
        
        // Initialize a file
        h5pp::File file("myDir/someFile.h5", h5pp::AccessMode::READONLY, h5pp::CreateMode::OPEN );
    
        // Initialize an empty a vector of doubles
        std::vector<double> v;
    
        // Read data. The vector is resized automatically by h5pp.
        file.readDataset(v, "myStdVector");
    
        // Alternatively, you can read by assignment
        v = file.readDataset<std::vector<double>>("myStdVector");


        return 0;
    }
```

**Notes**

If the type of the dataset is unknown, this can be queried with

```c++
h5pp::TypeInfo typeInfo = getTypeInfoDataset("myStdVector");
```
where TypeInfo is a struct with type-information like sizeof, and typeid of the dataset, or with

```c++
h5pp::DsetInfo dsetInfo = getDatasetInfo("myStdVector");
```
which returns a struct with all the information about the dataset
