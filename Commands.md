## What are commands?

**Commands** are ways for the users in your room to interact with your bot. Any chat message beginning with `!` is interpreted as an attempt to issue a command to the bot. These messages are then parsed for the name of the command and any possible arguments to the command.

There's no limit to what you're allowed to do with commands, though you should probably try to have your bot send a chat message relatively soon after receiving a valid command, so your users know things are working.

## Where do they fit into my directory structure?

Commands go in the `commands/` directory right under the base directory. Take a look at the [[Getting Started|Getting-Started#step-4-write-a-simple-starter-file]] page for an example. You can have subdirectories under `command/`, and any command modules in there will also be picked up.

If you have files under `commands/` which are *not* commands (that is, they don't have the exports listed as required below) they'll be ignored.

## How do I write commands?

Writing commands is easy! You simply write a command module and stick it in the right place in your directory structure, and it will be picked up automatically when the bot starts. There's just a few things to consider:

* **Aliases**: What names can your command be referred to by?
* **Access control**: What plug.dj roles have access to your command? What happens if someone without permission tries to use it?
* **Functionality**: What happens when your command is triggered?

These questions each correspond to an export from your command module. The following list is all of the recognized exports from the module:



Name | Type | Required | Description
-----|------|----------|------------
| context | Object | No | If defined, your `handler` and `insufficientPermissionsHandler` are called with this context as their `this` object. Otherwise they will have no context set. It is generally preferred to use the [[Global Object]] instead of setting a context where possible.
| handler | Function | Yes | The function to call when an authorized user triggers the command. The callback is invoked with two arguments:  the first is the [[command event|Events#CHAT_COMMAND]], and the second is the bot's [[Global Object]]. If a context is provided by the module, the callback is invoked within that context.
| insufficientPermissionsHandler | Function | No | This function is called when a user attempts to use the command, but are unable to because you've set the `minimumRole` higher than their role within the room. It receives the same arguments as the `handler` function, and its callback context is handled the same way.
| minimumRole | [[UserRole|Enums#UserRole]] | No | The minimum role a user must have to use the command. If not provided, all users can use the command. If this is set and a user with insufficient permission tries to use the command, and the `insufficientPermissionsHandler` is defined by the module, then the `insufficientPermissionsHandler` will be called.
| triggers | Array of Strings | Yes | These are the aliases which your command is known by. All of them are treated equivalently for purposes of triggering your command, but if your command handler wants to know which one was used, you can find that within the [[command event|Events#CHAT_COMMAND]] object passed to your handler.

## A simple example

Here, we'll show a simple command to print some information for users.

```JavaScript
var PlugBotBase = require("PlugBotBase");

function handler(event, globalObject) {
    globalObject.bot.sendChat("Hi! You can find out more about the bot here: https://github.com/me/mybot");
}

module.exports = {
    handler: handler,
    triggers: ["help", "info"]
};
```