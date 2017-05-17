## Changes in version 3

Version 3 is currently in beta status, but only the logging capabilities are the ones that are not finished. The main backup functions should work as expected so you can download it and try it (just to be sure, check the output if you do it in production). Please report any problem in the Issues section.

**There are breaking changes in this version**

* 7Zip is updated to version 16.04. You can use any other version if you wish.
* For maximum compatibility Net Framework 4.6.1 is required, up from version 4.6.
* The Microsoft Visual C++ 2017 Redistributable is required. You can find instructions of how to download it in https://social.msdn.microsoft.com/Forums/en-US/e653a57a-bc32-4134-87bf-df33058f0531/download-microsoft-visual-c-2017-redistributable?forum=vssetup.

**How to configure logging:**

The logging functions are based in NLog (http://nlog-project.org/), so you can configure the output using the nlog.config file. The official documentation (https://github.com/NLog/NLog/wiki/Configuration-file) shows you how to build one.

The included nlog.config file writes the output to:
* The console window
* A file located in the logfiles subfolder (check that HyperVBackup has write permissions to this folder)
* A log server, which allows you to monitor the backup in real time from another machine. For security, the default configuration uses a localhost address. You can use Sentinel (https://github.com/pablopioli/Sentinel) to watch the logs.
