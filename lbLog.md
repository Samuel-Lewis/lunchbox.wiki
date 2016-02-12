#Lunchbox - lbLog#
_Jump to [lbLog Code](https://github.com/Samuel-Lewis/lunchbox/blob/master/src/lbLog.cpp)_

#### How to use ####
1. Download the repo to your project. See [install details](https://github.com/Samuel-Lewis/lunchbox/wiki#install-details) for more.
2. Include `lbLog.h` in relevant files.
3. (Optional) Set your log levels by using [`quickSet()`](#void-quicksetint-newloglevel-int-newfileloglevel-int-newquitlevel). 
4. (Optional) If you want to start logging to an external file, you need to use [`startLog(...)`](#void-startlogstdstring-path-stdstring-filename-bool-addtimestamp)
5. You're set! To use, call any of log levels (excluding none and all), in capital letters, and pass it a stringstream (or just string). Eg: `ERROR("Can't find " << name);` or `INFO("Created life!");`. Special exception to `MARK()`, where you pass it no message.

For a working example, see [here](https://github.com/Samuel-Lewis/lunchbox/blob/master/example/example.cpp).

#### Log Levels ####
Thresholds for different severities of logging. lbLog will check for all log messages equal to and more severe than the set level. The levels are enums, and can be referenced by:
- `none`
- `fatal`
- `error`
- `warn`
- `info`
- `log`
- `mark`
- `all`  

These can be used in place of any int in the lbLog class. Eg:
```
lbLog::setLogLevel(lbLog::all);
lb::setQuitLevel(lbLog::fatal);
```

`LogLevel`: Level of logs visible from within the console. Defaults to none.  
`FileLogLevel`: Level of logs added to the external log file. Defaults to all.  
`QuitLevel`: Threshold to safely exit the program. Defaults to fatal.  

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
Set the threshold of log level that is visible to the user from the console during run-time. See [Log Levels](#log-levels) for the different levels. If not set, default is none.
- `newLevel`: New threshold for visible logs

***

#####`void setFileLogLevel(int newLevel)`  #####
Set the threshold of log level that is logged to the external file. See [Log Levels](#log-levels) for the different levels. If not set, default is all.
- `newLevel`: New threshold for external logs

***

#####`void setQuitLevel(int newLevel)`  #####
Set the threshold of what severity level the program will terminate, with error code 1. See [Log Levels](#log-levels) for the different levels. If not set, default is fatal.
- `newLevel`: New threshold for application termination

***

#####`void quickSet(int newLogLevel, int newFileLogLevel, int newQuitLevel)`  #####
A quick way to set all three levels.
- `newLogLevel`: New threshold for visible logs ([`setLogLevel`](#void-setloglevelint-newlevel))
- `newFileLogLevel`: New threshold for external logs ([`setFileLogLevel`](#void-setfileloglevel-newlevel))
- `newQuitLevel`: New threshold for application termination ([`setQuitLevel`](#void-setquitlevel-newlevel))