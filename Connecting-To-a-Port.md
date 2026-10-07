## Connecting external programs to your minecraft client

This page is if your making a program to connect to jsmacro, this isn't a how to guide, if your using someone else's program that has Synapmc as a dependency to connect to minecraft, reach out to them for issues. 

Info:
The remote is a plain tcp socket that allows other programs, other network devices (on local network), and with some more effort external connections like with a phone to send and receive json files from a client. 

* Same machine: `127.0.0.1:<port>` (default port `8765`)<br>
* Local network: the machine's LAN IP, e.g. `192.168.1.42:8765`<br>
* External network: if you don't know what your doing, probably don't do this, not safe to raw dog straight from the client. <br>


**To enable in game go to jsmacro's settings<br>**
`synapmc → Tpc Port→ Enabled = true`.<br>

## After Connecting

Upon connecting the server/program will receive info from the client. <br>
` ← {"type":"client_info","client":{"version":"1.8.9","name":"Steve","uuid":"...","headUrl":""}}` <br>
This initial response might be disabled by the client.<br>

If the client has a password the **first** message you send must send is an authentication message. Send each json object as 1 line.

```
→ {"type":"auth","password":"yourpassword","servername"}
← {"type":"auth","status":"ok"}
```

You can send a name to the client if there is no password.
{"type":"identify","name":"servername"}

### Sending messages to the game
After connecting (and authenticating if required), you can send commands:

| Type | Fields | Effect |
|------|--------|--------|
| `exec` | `lang`, `script` | Runs a script inside Minecraft. `lang` is `"lua"`, `"js"`, or `"py"`. |

```json
{ "type":"exec" , "lang":"lua" , "script":"Chat:log('hellow world')"}
```

If the script throws an error, the client replies with `{"type":"error","message":"..."}` back to the connected sender.

### Client Notifications

The Client may send these at any time:

| Type | When |
|------|------|
| `{"type":"connected","status":"ok"}` | Right after connecting (no-auth only) |
| `{"type":"auth","status":"ok"}` | Right after a successful auth |
| `{"type":"log","message":"..."}` | `synapmc:port():log(msg)` |
| `{"type":"<custom>","message":"..."}` |`synapmc:port():send(type, msg)` |
| `{"type":"ScriptError","lines","message":"..."}` | A script error or custom log from you |

