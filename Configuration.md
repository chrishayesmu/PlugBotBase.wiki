## How configuration works in PlugBotBase ##

Like [[event listeners]] and [[commands]], configuration is automatically picked up from a special directory in your project. In this case, it comes from the `config/` directory. Any file with the extension `.json` in this directory, or any of its subdirectories, will be interpreted as a configuration file.

Configuration serves two purposes in PlugBotBase:

1. To configure the bot itself (such as by setting its login credentials)
2. To provide configuration which your custom functionality can access (through the [[Global Object]])