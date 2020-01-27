# Examples


### Example 1: Writing std::vector
To write data to file simply pass any supported object and a dataset name to `writeDataset`.
This example shows how to do this with a vector of doubles.

```c++
    #include <h5pp/h5pp.h>
    
    int main() {
        
        // Initialize a file
        h5pp::File file("myDir/someFile.h5");
    
        // Initialize a vector with 10 doubles
        std::vector<double> v (10, 3.14);
        
        // Write the vector to file.
        // Inside the file, the data will be stored in a dataset named "myStdVector"
        file.writeDataset(v, "myStdVector");
        return 0;
    }
```


### Example 2: Reading std::vector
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
    
        return 0;
    }
```

### Example 3: Write and read an Eigen::Matrix

```c++
    #include <h5pp/h5pp.h>
    
    int main() {
    
        // Initialize a file
        h5pp::File file("myDir/someFile.h5", h5pp::AccessMode::READWRITE, h5pp::CreateMode::TRUNCATE);
    
        // Initialize a 10x10 Eigen matrix with random complex entries
        Eigen::MatrixXcd m1 = Eigen::MatrixXcd::Random(10, 10);
        
        // Write the matrix 
        // Inside the file, the data will be stored in a dataset named "myEigenMatrix" under the group "myMatrixCollection"
        file.writeDataset(m1, "myMatrixCollection/myEigenMatrix");
    
    
        // Read it back in one line. Note that we pass the type as a template parameter
        auto m2 = file.readDataset<Eigen::MatrixXcd> ("myMatrixCollection/myEigenMatrix");
    
        return 0;
    }
```

**Notes** 
* Once again we make use of file permissions in the constructor of `h5pp::File`, read more under [File permissions](#file-permissions).
* `h5pp` resizes `Eigen` containers automatically. Resizing of C-style arrays is left to the user.
* This time we put the dataset `myEigenMatrix` inside of the HDF5 group `myMatrixCollection`, which is automatically created by `h5pp`.
* We can use an alternative syntax to read datasets by assignment in one line.


### Example 4: Metadata in attributes
Metadata for a datasets or groups is stored in so-called "attributes". An attribute can be of any type, just like a dataset.
In fact, an attribute is very similar to a dataset, with the main difference being that it is supposed to be small and stored in the metadata headers of groups or datasets. 
Writing attributes works similarly with the function `writeAttribute(someObject,attributeName,targetLink)`.

```c++
    #include <h5pp/h5pp.h>
    #include <iostream>
    int main() {
    
        // Initialize a file
        h5pp::File file("myDir/someFile.h5", h5pp::AccessMode::READWRITE, h5pp::CreateMode::OPEN);
        // Write an integer to file
        file.writeDataset(42, "intGroup/myInt");
        // We can now write metadata, or "attributes" to the int.
        file.writeAttribute("this is some info about my int", "myInt_stringAttribute", "intGroup/myInt");
        file.writeAttribute(3.14, "myInt_doubleAttribute", "intGroup/myInt");
    
        // List all attributes associated with our int.
        // The following will print:
        //      myInt_stringAttribute
        //      myInt_doubleAttribute
        auto allAttributes = file.getAttributeNames("intGroup/myInt");
        for(auto & attr : allAttributes)std::cout << attr << std::endl; 
    
        // Read the attribute data back
        auto stringAttribute = file.readAttribute<std::string> ("myInt_stringAttribute", "intGroup/myInt");
        auto doubleAttribute = file.readAttribute<double>      ("myInt_doubleAttribute", "intGroup/myInt");
    
        return 0;
    }
```

**Notes** 
* Attributes can be written to groups or datasets. 
* A single dataset or group can have multiple attributes of different types. 
