# TO DO

* document order of config file search in readme
* document common usage in readme
* allow multiple command line config files, e.g. `myapp.exe -c config.01.json -c config.02.json`
* allow multiple environment variable config files, e.g. myapp.config.01 = ...
* automatically gather defaults and example config items from services which implement `HomeConfigurable` (which doesn't yet exist)
* automatically find split config files perhaps, e.g. `config.01.json` or `config.windows.Alices-Extra-Items.json`  `config.linux.02.Alices-Extra-Items.json` (where `Alices-Extra-Items` _should_ contain dashes or spaces, so not to be confused with `HomeConfigurable` service Class names, in case they need to be added too)
* chmod 600 new files automatically
* password replacements with MS API
* API to save settings, not just read
* auto-create config.json.example
* optional `.appname` folder
* clean up app name taken from assembly
* Have HomeConfig implement `IConfigurationRoot` and `IConfiguration`, including `Reload()`
* separate Builder and Configuration (but still allow HomeConfig to be instantiated with defaults/automatic builder)