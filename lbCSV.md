#Lunchbox - lbCSV#
_Jump to [lbCSV Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbCSV.cpp)_

#### How to use ####
1. Clone the repo into your project
2. Include `lbCSV.h` and `lbLog.h` in relevant files.
5. You're set! To use, call the the function [`read()`](#table-readstring-filename)

Note: At its current stage, lbCSV relies on lbLog to log any errors, and will crash without it. As long as you include the entire repo, and don't move things around, it should be all good though.

For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).

#####CSV Format####
lbCSV reads any text file, and will assume it's in standard CSV format. If there is an error with any of the formatting, you will be given everything up to the error. For an example of a valid CSV file for lbCSV, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/list.csv).

You can make the remainder of a line a comment by inserting a `#`. You can escape any #'s or commas by surrounding them with quotes. Eg:
```
# This is a comment line
value1,value2,value3 # The values will still be read, but this won't be.
value1,"value2,value2.5",value3 # There is still only 3 values on this line
```




***

###Documentation###
TABLE is a typedef of vector\< map \<string, string\> \>

#####`TABLE read(string fileName)`#####
Reads a the given file, and returns a TABLE of the rows and columns.
- `fileName`: name of file. This should include the path (relative from where the executable is) to the CSV, and the extension. eg: `"lists/mcu_list.txt"`.
 
***

That's it! Super simple stuff.