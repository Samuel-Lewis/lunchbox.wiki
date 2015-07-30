#Lunch Box - lbLog#
_Jump to [lbLog Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbLog.cpp)_

#### How to use ####
1. Download `lbLog.cpp` and `lbLog.h` and both files to your project.
2. In what ever .cpp or .h you need to log things, include the line: `#include "lbLog.h"`
3. At the start of your program's execution, you'll need to set your logging thresholds. To do this, look at [`setLogLevel`](#void-setloglevelint-newlevel), [`setFileLogLevel`](#void-setfileloglevelint-newlevel) and [`setQuitLevel`](#void-setquitlevelint-newlevel), eg:  
```
lbLog::setLogLevel(lbLog::none);
lbLog::setFileLogLevel(lbLog::all);
lbLog::setQuitLevel(lbLog::all);
```
or for a short cut, use [`lbLog::quickSet`](#void-quicksetint-newloglevel-int-newfileloglevel-int-newquitlevel)   
(See [Log Levels](#log-levels) for more info)

4. Note: This is step is not required if you only want run-time in-application debug logs. If however, you want to output to an external log file, just after setting your levels, call [`startLog()`](#void-startlog).
5. All set! Now, whenever you want to log a message, include in your code, any [Log Level](#log-levels), except for `none` and `all`, all in capital letters, and a message in brackets. Eg: `DEBUG("Hello world!");` or `FATAL("Can't even");`. Special exception for `MARK();`, where no message is given, rather it's just to mark that your program successfully reached this line of code.

For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/examples/lbLog_example.cpp).

#### Log Levels ####
Thresholds for different severities of logging. lbLog will check for all log messages equal to and more severe than the set level. The levels are enums, and can be referenced by:
- `none`
- `all`
- `fatal`
- `error`
- `warn`
- `info`
- `debug`
- `mark`  

These can be used in place of any int in the lbLog class. Eg:
```
lbLog::setLogLevel(lbLog::all);
lb::setQuitLevel(lbLog::fatal);
```
***

###Documentation###

#####`void startLog()`  #####
Start logging to an external file. Not needed to produce run-time logs. Default file is a .log in the same directory, named with a timestamp. Currently, there is only the availability for one log file at a time. To start a second, look at [`endLog()`](#void-endlog).

***

#####`void startLog(std::string path, std::string fileName, bool addTimeStamp)`  #####
Same as [`startLog()`](#void-startlog), except with a specified `path` and `fileName`, and the option for a timestamp. Do not include an extension, all logs will be '.log'.
- `path`: path to file. (Must include trailing forward slash '/')
- `fileName`: name of file. Does not need a full name if using timestamp. Eg fileName "" is valid (if addTimeStamp is true)
- `addTimeStamp`: true to append a timestamp after fileName.

***

#####`void endLog()`  #####
Ends the outputting of logs to the external file. Once the active log file is ended, you can start another. This does not stop visible logging to the user at run-time.

***

#####`void setLogLevel(int newLevel)`  #####
Must be set before run-time logs are visible. Set the threshold of log level that is visible to the user from the console during run-time. See [Log Levels](#log-levels) for the different levels.
- `newLevel`: New threshold for visible logs

***

#####`void setFileLogLevel(int newLevel)`  #####
Must be set before external logs are written to. Set the threshold of log level that is logged to the external file. See [Log Levels](#log-levels) for the different levels.
- `newLevel`: New threshold for external logs

***

#####`void setQuitLevel(int newLevel)`  #####
Must be set before any logs are made. Set the threshold of what severity level the program will terminate, with error code 1. See [Log Levels](#log-levels) for the different levels.
- `newLevel`: New threshold for application termination

***

#####`void quickSet(int newLogLevel, int newFileLogLevel, int newQuitLevel)`  #####
A quick way to set all three levels. Especially useful for short tests.
- `newLogLevel`: New threshold for visible logs ([`setLogLevel`](#void-setloglevelint-newlevel))
- `newFileLogLevel`: New threshold for external logs ([`setFileLogLevel`](#void-setfileloglevel-newlevel))
- `newQuitLevel`: New threshold for application termination ([`setQuitLevel`](#void-setquitlevel-newlevel))