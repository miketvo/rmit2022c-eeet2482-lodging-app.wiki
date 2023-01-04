Assigned to [@LaansDole](https://github.com/LaansDole).

# Introduction
This document is a user manual of DatabaseFile class. 
**DatabaseFile** is a class to help you load/create your data in the map to a .csv file and vice versa - unload the data in the .csv file to the map. If you have used file stream before <stream> to work with file in C/C++, you will be familiar with some functions in the **DatabaseFile** class. <br></br>
_For more details, refer to the DatabaseFile.h file._

# Getting Started
## Import the DatabaseFile class to the working file:
`#include "utils/io/DatabaseFile.h"`
## To create an instance of DatabaseFile class from the constructor, see the instructions below:
`utils::io::DatabaseFile dtb("Document.csv");` or `utils::io::DatabaseFile dtb;` <br></br><br></br>
**Note derived from this line in the file:** _`explicit DatabaseFile(const std::string &path = "", const std::string &delim = ",");`_
- dtb is the object name of the DatabaseFile class.
- "Document.csv" is the name of the file on the disk, it will associate this file path to object.<br></br>
_Take note that if there are no associated file with this path, it will default to ""_
- By default, the delimiter (delim) is "," , but you can set the delim to any character. <br></br><br></br>
**What is delimiter?** Delim is the character (usually a coma (',')) that separates different data in your .csv file, usually in a [key,value] pair (for example: [id,name]). This will be clearer in other parts below, but you can think the key as the head of a table.
_Take note that there are no space between different data in the .csv file_

# To start writing data into the file: `.write()` function usage

**Note derived from this line in the file:** _`bool write(std::vector<std::map<std::string, std::string>> &data);`_ <br></br><br></br>
- Include the necessary libraries based on the parameters in the write() function.
- Note that this is a boolean function, meaning it will return true if the file has been successfully written into the file. <br></br>
_**Overview note (detailed instructions below):**_ By default, whenever you write new data into the .csv file, the new data will override the old data in the file. To continue writing more lines to the file, you can either read the file to and use `.size()` function to get the number of records in the .csv file and continue writing from there, or continue creating map in the vector map.
### In order to write something into the .csv file, you need to have data first in the DatabaseFile object (obviously, otherwise you will write nothing into the file), therefore:
You can first create a vector map named `data`: <br></br>
`std::vector<std::map<std::string, std::string>> data;` <br></br><br></br>
The `data` vector map will record the map that contains the key-value pair, which then load those key-value pairs to the .csv file. See the example below: <br></br>
```
for (int i=0; i<3; i++) {
        std::map<std::string, std::string> map;
        map.emplace("id",std::to_string(i));
        map.emplace("name", "tony" + std::to_string(i));
        data.push_back(map);
    }
```
_Note: To save time, you can google the above functions like `.emplace()` and `.push_back()` to see what they do_ <br></br><br></br>
**To explain the example above:**
- For every loop i in the for-loop, the map will take a std::string type key and std::string type value.
- You can create as many key-value pairs as you need.
- These key-value maps are then loaded into vector map.
### You can then load the vector map named `data` to the DatabaseFile object named `databaseFile` showed as below: <br></br>
`databaseFile << data;` or `databaseFile.load(data)`
### By then, after this step you can use `databaseFile.write()` or `databaseFile.write("Document.csv")` (if you have not declared an associated file to the DatabaseFile object before) to load your data to the .csv file (Document.csv file in this example) <br></br>
In the Document.csv
```
id,name
0,tony0
1,tony1
2,tony2
```

# To start reading data into the file: `.read()` function usage
**Note derived from this line in the file:** _`bool read(std::vector<std::map<std::string, std::string>> &data);`_ <br></br>
- Include the necessary libraries based on the parameters in the write() function.
- Note that this is a boolean function, meaning it will return true if the file has been successfully written into the file. <br></br>
- Throw std::fstream::failure if file I/O operation failed (File not found). (return != 0 false)
- Throw utils::io::exceptions::corrupted_database if encounters a malformed database entry (such as wrong format). (return != 0 false) <br></br>
Call `databaseFile.read()` or `databaseFile.read("Document.csv")` to unload the data from the Document.csv to `databaseFile`. <br></br>
Similar to `.write()` function, you need to have a vector map for the `databaseFile` to unload to. Therefore: <br></br>
`std::vector<std::map<std::string, std::string>> data;` <br></br> 
### You can then unload `databaseFile` to vector map named `data` showed as below: <br></br>
`databaseFile >> data;` or `databaseFile.unload(data)`










