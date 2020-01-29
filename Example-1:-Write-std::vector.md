To write data to file simply pass any supported object and a dataset name to `writeDataset`.
This example shows how to do this with a vector of doubles.

```c++
#include <h5pp/h5pp.h>

int main() {

    // Initialize a file
    h5pp::File file("exampledir/example1.h5");

    // Initialize a vector with 10 doubles
    std::vector<double> v (10, 3.14);

    // Write the vector to file.
    // Inside the file, the data will be stored in a dataset named "myStdVector"
    file.writeDataset(v, "myStdVector");
    return 0;
}
```
**Notes**