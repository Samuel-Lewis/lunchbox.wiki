#Lunch Box - lbString#
_Jump to [lbString Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbString.cpp)_

#### How to use ####
1. Download and include the .cpp and .h to your project.
2. You're all set! There is no initialiser or extra work to be done. You can now call the functions as needed.

#### Example ####
More in depth [example](https://github.com/Samuel-Lewis/lunchbox/blob/master/examples/lbString_example.cpp) can be found in the repo
```
// Split the phrase "I got me some apples" into seperate words
vector<string> words = lbString::split("I got me some apples", " ");

// Remove all instances of "green" from a phrase
string str = "That green grass sure is like green grass";
lbString::remove(str,"green");
// str is now "That grass sure is like grass"

```

***

###Documentation###

#####`void toUpper(std::string myString)`  #####
Converts all chars within `myString` to upper case.
- `myString`: Standard string you want to convert to upper case

***

#####`void toLower(std::string myString)`  #####
Converts all chars within `myString` to lower case.
- `myString`: Standard string you want to convert to lower case

***

#####`void remove(std::string myString, std::string item)`  #####
Searches `myString` for the given `item` and removes all instances of it.
- `myString`: Standard string you want to search in
- `item`: String of characters that you want to remove from `myString`

***

#####`std::vector<std::string> split(std::string myString, std::string delim)`  #####
Splits `myString` into a collection of sub strings, and returns a vector. The string is separated by `delim`, and will not return the `delim` string in any element.
- `myString`: Standard string you want to split apart
- `delim`: The delimiter that you want to split your string at.

***

#####`void getAlpha(std::string myString)`  #####
Strips `myString` down to only letters from the alphabet. This includes the removal of whitespace.
- `myString`: Standard string you want to reduce.