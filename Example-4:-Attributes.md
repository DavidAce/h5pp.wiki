Metadata for a datasets or groups is stored in so-called "attributes". An attribute can be of any type, just like a dataset.
In fact, an attribute is very similar to a dataset, with the main difference being that it is supposed to be small and stored in the metadata headers of groups or datasets. 
Writing attributes works similarly with the function `writeAttribute(someObject,attributeName,targetLink)`.

```c++
#include <h5pp/h5pp.h>
#include <iostream>
int main() {

    // Initialize a file
    h5pp::File file("exampledir/example-step4-attributes.h5", h5pp::FilePermission::REPLACE);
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
    for(auto &attr : allAttributes) std::cout << attr << std::endl;

    // Read the attribute data back
    auto stringAttribute = file.readAttribute<std::string>("myInt_stringAttribute", "intGroup/myInt");
    auto doubleAttribute = file.readAttribute<double>("myInt_doubleAttribute", "intGroup/myInt");
    std::cout << "StringAttribute = " << stringAttribute << std::endl;
    std::cout << "doubleAttribute = " << doubleAttribute << std::endl;
    return 0;
}
```

**Notes** 
* Attributes can be written to groups or datasets. 
* A single dataset or group can have multiple attributes of different types. 
