# Creating a SynapMc Repo

A repo is basically a text file that list a bunch of links with some hashtags.

---

## Manifest

```json
{
  "name": "MyRepo",
  "source": "https://github.com/you/myrepo",
  "author": "yourname",
  "scripts": [...]
}
```


---
## Script entry

```json
  "scripts": [
    {
      "name": "Jsmacro's  Lua Installer",
      "author": "Ghostmode65",
      "source": "https://raw.githubusercontent.com/Ghostmode65/Synapcmc-Extension/refs/heads/main/repository/lua/autoinstall/Lua-1.2.2.js",
      "destination": "scripts/library/SynapMc/Lua/",
      "version": "1.0.0",
      "description": "Auto downloads the lua extension by wagyourtail the creator of Jsmacro's. ",
      "imageurl": "https://raw.githubusercontent.com/Ghostmode65/Synapcmc-Extension/refs/heads/main/repository/lua/autoinstall/image.png",
      "isApi": false,
      "isExecuteReady": true,
      "server": null,
      "register": {
        "type": "keydown",
        "key": "key.keyboard.keypad.4"
      }
    }
  ]
```

| Field | Type | Description |
|-------|------|-------------|
| `source` | string | **Direct URL to the script file.** Must be a raw file link|
| `destination` | string | Install path hint, relative to `.jsMacros/`. Usually `"scripts/library/"` or `"scripts/macros/"`. SynapMc appends `<repoName>/` automatically to avoid collisions. |
| `version` | string | Overwrites only occur if version number is higher then currently installed. |
| `imageurl` | string\|null | Banner image for the card. Wide images (3:1 ratio or wider) display best. Set `null` to skip. |
| `category` | string| Api is for scripts that need callbacks as executing from synap doesn't support, use getString() to get the string and load|
| `isExecuteReady` | boolean | If your script ready to use right out the box, Execute button appears in the dashboard (requires webhook). |
| `register` | object\|null | Auto-registers a JsMacros trigger on install. See below. |

---

## `register` field

Scripts that planned to be registered have to be in the macro folder, you will see a ⚠ warning label if your script doesn't end up in script/macro/ while having register values set.

Set to `null` if the script needs no trigger.

**Key binding:**
```json
{ "type": "keydown", "key": "key.keyboard.keypad.4" }
{ "type": "keyup",   "key": "key.keyboard.keypad.4" }
```

**Event listener:**
```json
{ "type": "event", "event": "JoinedWorld" }
```

---
**If your still reading this far I've made repo's even easy for you to make** <br>
<br>
Jsmacros Settings → synapmc → Repos → Open Repo Browser <br>
Create Manifest → Enter the values you dream of for your script but hold off on source url's <br>
If your stuck ask Chatgtp <br>

Press download manifest.json and add that to a github you just now found out you have to make (or github alternative)<br>
Find `manifest.json` on GitHub, click **Raw**, copy the URL.
* It will look like: `https://raw.githubusercontent.com/you/myrepo/main/manifest.json `<br>
* This is the url you will be sharing to other player's soon so they can see your scripts <br>

Upload your scripts to github as well and get the same raw url like you did with manifest.json.<br>
Now we journey back to Synapmc in your browser and add your repo source url `manifest.json` and script urls in source after pressing add script.<br>
Now go and share your url to `manifest.json` to everyone you know.

## File Types
| Field | Description |
|-------|------------|
| `jar` | Will download to `/LanguageExtensions/` folder |
| `exe` | Will download to the desktop  |


