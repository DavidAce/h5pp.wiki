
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

