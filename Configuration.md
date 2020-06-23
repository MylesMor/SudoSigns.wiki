# signs.yml
The main configuration file for this plugin is `signs.yml`. 

It is not recommended to edit this file directly in case you may a mistake, as this would render all signs invalid until fixed again (meaning they could be broken in-game and their configuration would then be lost).

However, if you do decide to edit this, use `/ss reload` in-game. This will either show you if the whole configuration file is invalid, or display which signs have an invalid configuration so that you can attempt to fix them before performing a full server reload. 

## Errors
* If the whole file is invalid due to a YML syntax error, a message will be displayed stating that `There was an error with the SudoSigns Config!`. This should be fixed before the next server reload/restart.
* If an individual sign is invalid (often caused by a wrong location or a sign is no longer present on that block), it will say `Config successfully reloaded! Found 2 invalid sign(s):` followed by a list of the invalid signs. Again, this should be fixed by either typing `/ss purge <name>` or clicking the text, or by placing a sign in the position where the config suggests that there should be one.

## Example
An example of how the `signs.yml` file might look with 1 sign is provided below:

![Config example](https://mylesmor.dev/sudosigns/config.jpg)