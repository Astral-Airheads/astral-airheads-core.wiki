# Logging

Pretty sure you knew about logging already and you don't need an explanation what is application logging.

## Basic Usage

### `Logger`

**Default settings**
```cs
using AstralAirheads.Logging;

using var logger = new Logger(LoggerSettings.Default);
logger.LogInfo("This is an informational message!);
```

**Custom settings**
```cs
using AstralAirheads.Logging;

var settings = new LoggerSettings(
    // main output 
    LoggerDestination.File,
    // err output
    LoggerDestination.Error,
    // should we close the writer on dispose?
    false,
    // minimum level
    MessageLevel.Info,
    // log file name
    "myapp.log",
    // enable colors
    true
);

using var logger = new Logger(settings);
logger.LogInfo("This is an informational message!);
```
## Message format
The formatted message follows the pattern: "LEVEL - HH-mm-ss-MM-dd-yyyy - filename:line - message"

So, when doing this:
```cs
logger.LogInfo("This is an informational message!");
```

Then, this is what the final output looks like:
```log
INFORMATION - 23-50-00-12-31-2024 - Program.cs:2 - This is an informational message!
```

