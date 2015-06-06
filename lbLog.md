#Lunch Box - lbLog#
_Jump to [lbLog Code](https://github.com/Samuel-Lewis/Utils-LunchBox/tree/master/lbLog)_

#### How to use ####
1. Download `lbLog.cpp` and `lbLog.h` and both files to your project.
2. In what ever .cpp or .h you need to log things, include the line: `#include "lbLog.h"`
3. At the start of your program's execution, you'll need to set your logging thresholds. To do this, look at [`setLogLevel`](#void-setloglevelint-newlevel), [`setFileLogLevel`](#void-setfileloglevelint-newlevel) and [`setQuitLevel`](#void-setquitlevelint-newlevel), eg:  
```
lbLog::setLogLevel(-1);
lbLog::setFileLogLevel(0);
lbLog::setQuitLevel(1);
```
4. Note: This is step is not required if you only want run-time in-application debug logs. If however, you want to output to an external log file, just after setting your levels, call [`startLog()`](#void-startlog).
5. All set! Now, whenever you want to log a message, include in your code any of the below log level tags, and a message in brackets. Eg: `DEBUG("Hello world!");` or `FATAL("Can't even");`. Special exception for `MARK()`, where no message is given, rather it's just to mark that your program successfully reached this line of code.

#### Log Levels ####
Thresholds for different severities of logging. lbLog will output all log messages equal to and less than the set level, with the exception of -1 and 0.
- -1 = All logging disabled
- 0 = All logging enabled
- 1 = `FATAL` (Recommended Quit level)
- 2 = `ERROR`
- 3 = `WARN`
- 4 = `INFO`
- 5 = `DEBUG`
- 6 = `MARK`

***

###Documentation###

#####`void startLog()`  #####
Start logging to an external file. Not needed to produce run-time logs. Default file is a .log in the same directory, named with a timestamp. Currently, there is only the availability for one log file at a time. To start a second, look at [`endLog()`](#void-endlog).

***

#####`void startLog(std::string path, std::string fileName)`  #####
Same as [`startLog()`](#void-startlog), except with a specified `path` and `fileName`.  
- `path`: path to file. (Must include trailing forward slash '/')
- `fileName`: name of file. (Must include file extension. Recommended .log)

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