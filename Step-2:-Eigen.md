```c++
#include <h5pp/h5pp.h>

int main() {
#if __has_include(<Eigen/Core>)
    // Initialize a file
    h5pp::File file("exampledir/example-step2-eigen.h5", h5pp::FilePermission::REPLACE,0);

    // Initialize a 10x10 Eigen matrix with random complex entries
    Eigen::MatrixXcd m1 = Eigen::MatrixXcd::Random(5, 5);

    // Write the matrix
    // Inside the file, the data will be stored in a dataset named "myEigenMatrix" under the group "myMatrixCollection"
    file.writeDataset(m1, "myGroup/myEigenMatrix");

    // Read it back in one line. Note that we pass the type as a template parameter
    auto m2 = file.readDataset<Eigen::MatrixXcd>("myGroup/myEigenMatrix");

    std::cout << m2 << std::endl;
#else
    std::cout << "Example 3 skipped: Eigen 3 is disabled" << std::endl;
#endif
    return 0;
}
```

**Notes** 
* Once again we make use of file permissions in the constructor of `h5pp::File`, read more under [File permissions](#file-permissions).
* `h5pp` resizes `Eigen` containers automatically. Resizing of C-style arrays is left to the user.
* This time we put the dataset `myEigenMatrix` inside of the HDF5 group `myMatrixCollection`, which is automatically created by `h5pp`.
* We can use an alternative syntax to read datasets by assignment in one line.

