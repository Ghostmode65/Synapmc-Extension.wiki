## Color Picker
- Hex colors will highlight their respective color in editor
- Insert Custom Hex colors by right clicking
- Save colors and view recent

## Script History
Warning do not rely on this to save your scripts, this is a last resort.
- In Editor you can restore older versions.
- Deleted scripts are stored in scripts/trash/ for 7 days.

## Snippets
Often there is useful but similar snippets of code to paste, this just makes it less repetitive. Code once and paste forever.  

Operations | Info
|---------|-----|
`#indent` at start| If there is code before the snippet, the snippet will be pasted below the existing code on a new line.
`#mouse` | After pasting the text cursor will move here
`#space` | Adds a space
`#indent` at end|  If there is code after the snippet, the snippet will be pasted above the existing code on a new line.

Example:
```
#indent
for i = 1, 64 do
  #mouse  
end
#indent
```

## Word search
Ctrl + f in editor to search / replace words
