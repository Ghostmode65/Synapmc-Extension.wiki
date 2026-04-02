**Docs**

| Webhook | Info |
|-----------------|-----------|
`send(type <string> , message <string>)` | Sends `{"type": "<type>", "message": "<message>"}` to all connected clients.
`log(message <string>) ` |  Short for `send("log", message)`.
`sendRaw(json)` | Sends a Json string
`isConnected()` | Returns `true` if at least one client is connected.

| Repo <repo name/null> | Info |
|-----------|------|
`add(url <string to raw manifest>)` | Add a repo |
`remove(name)` | Uninstall a script |
`list()` | List all scripts from a repo or in repo(name) as map with manifests values|
`getString(name)` | Returns the raw string from source, useful for load() and getting callbacks|
`refresh()`| pulls the latest manifest |
`isInstalled(name)` | returns a true if installed|
`install(name)` | supports jar, exe and scripts. check out [Repositories](../../wiki/Repositories) to see download locations|


| Other | Info |
|-----------------|-----------|
`roaming()`| returns absolute path to `/.jsmacros/` folder where all minecraft client's are in unity
`download(url <string>, savePath <string>, overwrite <boolean>)` | Downloads a script relative to roaming/.jsMacros/ <br> Returns filename

## Extra:
- Any script in `.jsmacro/script/load/` is ran at game launch