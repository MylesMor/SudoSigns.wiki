## Important information 
* A _player command_ is executed by the player and the player must, therefore, have the correct permissions.
* A _player command with permissions_ is executed as the player (but the player is given OP for the duration of the command). **This is discouraged for security reasons, please use a console command where possible.**.
* A _console command_ is executed by the console and doesn't require the player to have the relevant permission.
* Player commands will always execute before console commands.

## Commands list
The following table lists all of the commands and permissions associated with each one.
* <> indicates a required argument.
* [] indicates an optional argument. In the case where these appear, the sign you'd like to perform the command on can be clicked instead of the argument.

**All of the commands are for admin/staff use only, average players should not have any permissions.** In particular,
the `sudosigns.console` permission would allow players to execute **_any console command_**, so this is very important.

| Action   | Command                                    | Description                                                         | Permission         |
|----------|--------------------------------------------|---------------------------------------------------------------------|--------------------|
| Help     | `/ss help`                                 | Displays the help menu.                                             | `sudosigns.help`   |
| Create   | `/ss create <name>`                        | Creates a SudoSign with the specified name.                         | `sudosigns.create` |
| Edit     | `/ss edit [name]`                          | Displays the editor for the specified SudoSign.                     | `sudosigns.edit`   |
| Delete   | `/ss delete [name]`                        | Deletes the specified SudoSign (but not the Sign block).            | `sudosigns.delete` |
| Run      | `/ss run [name]`                           | Runs a SudoSign's commands remotely.                                | `sudosigns.run`    |
| Teleport | `/ss tp <name>`                            | Teleport to a SudoSign.                                             | `sudosigns.tp`     |
| View     | `/ss view [name]`                          | Displays the details of a SudoSign in chat.                         | `sudosigns.view`   |
| Copy     | `/ss copy [old-sign-name] <new-sign-name>` | Copies the specified SudoSign's commands/permissions to a new sign. | `sudosigns.copy`   |
| List     | `/ss list`                                 | Lists all SudoSigns.                                                | `sudosigns.list`   |
| Near     | `/ss near [radius]`                        | Lists SudoSigns within a specified radius (default 5 blocks).       | `sudosigns.near`   |
| Reload   | `/ss reload`                                | Reloads the SudoSigns config. | `sudosigns.reload`|
| Purge    | `/ss purge [name]`                          | Removes a specified invalid entry from the config (leave name blank to purge all invalid entries). | `sudosigns.purge`|
| Fix     | `/ss fix [name]                             | Fixes a specified invalid entry by automatically replacing the sign in the correct position (leave name blank to fix all invalid entries).


## Adding and removing commands
1. Edit the sign using the steps linked [here](wikipage).
2. Click the command block.
3. This page shows all the commands currently assigned to the sign.
4. Click the writeable book at the bottom.
5. Select either a player command (the player using the sign must have the correct permissions) or a console command.
6. Enter the command in chat.
7. You will now see your command listed as a book on the page.
8. If you'd like to remove the command, click the relevant book.
