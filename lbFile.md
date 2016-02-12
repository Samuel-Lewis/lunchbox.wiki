#Lunchbox - lbFile#
_Jump to [lbFile Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbFile.cpp)_

#### How to use ####
1. Download the repo to your project. See [install details](https://github.com/Samuel-Lewis/lunchbox/wiki#install-details) for more.
2. Include `lbFile.h` in relevant files.
3. Your set! Now use any of the tools below.

_**NOTE:**_ This is untested on Windows machines. It will almost definitely crash. Please see this [issue](https://github.com/Samuel-Lewis/lunchbox/issues/1) for more details.

#### Example ####
For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).

***

###Documentation###

As with standard C++, all paths are relative to where the executable lies.

#####`std::vector<std::string> getFileContents(std::string filePath)`  #####
Returns a vector of all the lines of the given file at `filePath`.
- `filePath`: Path to file to read

***

#####`std::vector<std::string> getContentsOfDir(std::string directoryPath)`  #####
Returns a vector of strings, of all the names with extensions of files (not directories) in a given folder. It does not recurse into subfolders.
_**NOTE:**_ Experimental. Has not been tested on windows. See this [issue](https://github.com/Samuel-Lewis/lunchbox/issues/1) for more details. 
- `directoryPath`: Name of directory to search.

***

#####`void writeToFile(std::string filePath, std::string contents)`  #####
Append text to a given file.
- `filePath`: Name of file to append text to.
- `contents`: String to append to file.