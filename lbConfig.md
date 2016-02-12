#Lunchbox - lbConfig#
_Jump to [lbConfig Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbConfig.cpp)_

#### How to use ####
1. Download the repo to your project. See [install details](https://github.com/Samuel-Lewis/lunchbox/wiki#install-details) for more.
2. Include `lbConfig.h` in relevant files.
3. Use an instance of lbConfig to load your config file with [`read()`](#void-readstdstring-filename)
4. Get your values using [`.get(string)`](#void-getstdstring-key)

##### Config file format #####
The config file is setup to be simple and lightweight. The format is `<key>=<data>`, where you [`.get(key)`](#void-getstdstring-key) and are returned the corresponding `data`. Any whitespace around the `<key>` or `<data>` is removed.  
`<key>` can be any string, with or without whitespace. A '#' can be used, as long as it's not the first character. Currently there is no way to escape '='.  
`<data>` follows similar rules, except can include '#' or '=' wherever.  

Comment lines are anything where the first non whitespace character is a '#'.

#### Example ####
For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).
```
// myConfigFile.txt
# some values
int_val = 30
```
```
// sourcefile.cpp
lbConfig cfg;
cfg.read("myConfigFile.txt");
int myIntVal = cfg.get<int>("int_val");
```

***

###Documentation###

#####`void read(std::string fileName)`  #####
Loads the content of your external config file.
- `fileName`: Path to config file

***

#####`void get(std::string key)`  #####
Returns the value of the config variable `key`. This can also be done using operator[].
- `key`: Name of variable in config file.

***

#####`void get<type>(std::string key)`  #####
Returns the value of the config variable `key`, and returns as data type `type`. 
- `key`: Name of variable in config file.
- `type`: Datatype to get value as. Note, conversion is made via stringstream. Incompatible types will cause compiler errors.