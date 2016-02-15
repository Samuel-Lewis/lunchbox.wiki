#Lunchbox - lbConfig#
_Jump to [lbConfig Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbConfig.cpp)_

#### How to use ####
1. Download the repo to your project, and include it. See [install details](https://github.com/Samuel-Lewis/lunchbox/wiki#install-details) for more.
2. (Optional) Set a default path to your configs using [`defaultDir()`](#void-defaultdirstdstring-filepath)
3. You're set! You do not need to load files manually, they will be loaded and cached as they are required.

##### Config file format #####
The config file is setup to be simple and lightweight. The format is `<key>=<data>`, where you [`.get(key)`](#type-gettypestdstring-key) and are returned the corresponding `data`. Any whitespace around the `<key>` or `<data>` is removed.  
`<key>` can be any string, with or without whitespace. A '#' can be used, as long as it's not the first character. Currently there is no way to escape '='.  
`<data>` follows similar rules, except can include '#' or '=' wherever.  

Comment lines are anything where the first non whitespace character is a '#'.

#### Example ####
The most used function is getting a value from a file. It follows along the format of:  
`lbConfig::file(myFile).get<myType>(myValue);`
`myFile` must include the extension.

For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).
```
// config.txt
# some values
int_val = 30
str = This is my string
```
```
// sourcefile.cpp
int myIntVal = lbConfig::file("config.txt").get<int>("int_val");
string myString = lbConfig::file("config.txt").get("str");
```

***

###Documentation###

#####`file(std::string fileName)`  #####
Gives access to a given config file.
- `fileName`: Path to config file. This is relative to the default directory.

***

#####`std::string get(std::string key)`  #####
Returns the value of the config variable `key`. You must use this from a file.
- `key`: Name of variable in config file.

***

#####`type get<type>(std::string key)`  #####
Returns the value of the config variable `key`, and returns as data type `type`. 
- `key`: Name of variable in config file.
- `type`: Datatype to get value as. Note, conversion is made via stringstream. Incompatible types will cause compiler errors.

***

#####`void defaultDir(std::string filePath)`  #####
Sets the default directory. This sets where all the paths and calls are relative from for lbConfig only.
- `filePath`: Name of default directory to search in.

***

#####`void clearCache()`  #####
Clears all loaded data from files, so you can free memory or refresh the configs.
