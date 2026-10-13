# No scripting knowledge required
Easily browse a selection of scripts, extensions, programs, and mods. <br>
Filter scripts by server, version, and language. <br>

Most creators don't use Synapmc, so they may not have a manifest. Just add their GitHub repo and Synapmc will attempt to auto generate one. <br> 

Creators can also include a Discord and donation link on their repos. <br>

To access the Repository Dashboard (Package Manager) open `Jsmacros → Click Repository` in the bottom left.



# Creating a SynapMc Repo

In repository browser, turn on creator mode in settings to get access to `Create Manifest` to easily setup a manifest to share your own scripts.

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

## File Types
| Field | Description |
|-------|------------|
| `extensions` | Will download to `/extensions/` folder |
| `exe` | Will download to the desktop  |
| `Api Script` | Will download to .jsmacros/scripts/library/ |



