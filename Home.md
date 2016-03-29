You can use this unit for lightweight logging in your application.

## How to start using it
Download the latest version of unit from [Releases](https://github.com/petrSchreiber/Log007/releases/)

Since then, you should be able to reference it easily as:

    #include "Log007.tbasicu"

## Examples of usage
The logger has two modes of operation - one keeps appending to file:

    dim agent as Log007(APP_SourcePath + "log.txt")

... and the other allows reseting the file with each session:

    dim agent as Log007(APP_SourcePath + "log.txt", true)

Since then, you can use the object to log through your project. The logging is designed to be decorated with severity level and context.

Supported severity levels are:
- debug
- info
- warn

Example of loggers use:

    agent.Note "debug", "FileLoader", "File handle is" + handle
    agent.Note "info", "FileLoader", "File opened successfuly"
    agent.Note "warn", "FileLoader", "Could not open file, retrying"

Please note that in case the logged message contains any line breaks, they will be replaced with _$CR_ and/or _$LF_ string in the logged text.

There are two more severities with special handling:
- error
- fatal

The first one does log a message as any other, but you can use _Log007_ to query information about current logging, to make further decisions. For example:

    if agent.InTrouble then
      PrintL "Problem found: " + agent.LastTrouble
    else
      ' -- do something else
    end if

This will print out error in case any message with _error_ severity has been recorded previously.

The second special severity level, fatal, is even more cruel and that is where does the "license to kill" in description come from. In case you log a message with severity of _fatal_ anywhere in code, it will also stop the execution with message for user displayed on screen:

    agent.Note "fatal", "FileLoader", "There is no memory left to load the file"

In case you want to temporarily disable logging to file, you can use:

    agent.TakeNotes(false)

...and to enable it again:

    agent.TakeNotes(true)

##Where to get support
Please join us at the heart of ThinBASIC - at official forums. There is dedicated [discussion](http://www.thinbasic.com/community/showthread.php?12674-Log007-lightweight-logger-with-license-to-kill)