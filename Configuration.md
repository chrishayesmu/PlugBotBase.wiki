## How configuration works in PlugBotBase ##

Like [[event listeners]] and [[commands]], configuration is automatically picked up from a special directory in your project. In this case, it comes from the `config/` directory. Any file with the extension `.json` in this directory, or any of its subdirectories, will be interpreted as a configuration file.

Configuration serves two purposes in PlugBotBase:

1. To configure the bot itself (such as by setting its login credentials)
2. To provide configuration which your custom functionality can access (through the [[Global Object]])

There is very little required configuration to get a bot up and running.

## Writing a configuration file (or files) ##

Writing configuration is simple; just add a [JSON](http://www.json.org/) file to the right directory and you're done. Here's an example file (call it `config/credentials.json`) which contains the bare minimum to start the bot:

```json
{
    "PlugBotBase" : {
        "botEmail" : "myemail@mybot.com",
        "botPassword" : "password",
        "roomName" : "myplugroom"
    }
}
```

Of course, you can add much more than this to help power your own bot. It's recommended to contain all of your bot's personal configuration under one top-level key, such as how we've used `PlugBotBase` as the base key for all of the out-of-the-box configuration. Here's another example:

```json
{
    "PlugBotBase" : {
        "botEmail" : "myemail@mybot.com",
        "botPassword" : "password",
        "roomName" : "myplugroom"
    },
    "MyMusicBot" : {
        "numberOfMehsToForceSkip" : 5,
        "welcomeNewUsersToRoom" : true
    }
}
```

Using configuration like this allows you to easily adjust the behavior of your bot without touching code.

## Gotchas ##

1. **Configuration is immutable by default.** After the configuration files have been read, it's not possible to programmatically change any of the config values. This helps keep your bot simple to understand; config is not something which you tend to change during the lifetime of a program. This setting can be overridden if you feel that it's justified - for example, if you have a command line or web interface to allow changing configuration while the bot is running. (TODO add link)
2. **Overlapping configuration is non-deterministic.** If you have the same key with different values in two config files, there's no telling which one will win. PlugBotBase is able to provide defaults for the built-in configuration files through a different mechanism.

## Built-in config options ##

You can find a full listing of the available built-in options [[here|Config options]]. Remember that all built-in options go under the `PlugBotBase` key.