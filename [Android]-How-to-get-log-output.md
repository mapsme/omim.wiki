![asdf](https://s.mail.ru/XbQo/hUGNG4wJD)In order to get logs from **release** you should:

1. Go to the search and type **?enableLogging** command in the search field. That command makes setting "Enable logging" visible for a user - ![](https://s.mail.ru/XbQo/hUGNG4wJD)
2. After that, a user can enable or disable logging.
3. All log files are located in the external storage of the app, i.e. /sdcard/Android/data/com.mapswithme.maps.pro.*/files/logs/ - http://clip2net.com/s/3HCw6yA.
4. Besides the log folder, there you can find a zip archive - http://clip2net.com/s/3HCwtkk. A log folder is **zipped each time** when the **app goes to the background**.
5. If you want to hide log setting, type **?disableLogging** command in the search field. Once after that, logging will be disabled and setting will be gone.

In the **beta** build, logging is enabled by default.

In the **debug** build, logs are written to the system **logcat**.

**Important note:** a max size of each log file is 3 mb. When limit is reached, the writing begins from the start.

**Important note:** an implicit search command **?enableLogging** was chosen to enable logging, because this setting is supposed to be used in special/debug cases, **not for regular user**.

**Core messages** are logged with **MapsmeCore** tag. Messages with log level INFO and higer are written into LogCat. Other messages are written either to file or completely into LogCat depending on a build type.