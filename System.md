## FormatKeyboardShortcut(...)

Format a keyboard shortcut correctly, according to the OS vendor guidelines.

```lua
print(Ellyb.System:FormatKeyboardShortcut("Shift", "Click")
-- On Windows: Shift + Click
-- On macOS: Shift-Click
```

## FormatSystemKeyboardShortcut(...)

Format a keyboard shortcut that is system dependent (like copy and paste). It will use the OS vendor guidelines and replace the keys to the corresponding ones for macOS.

```lua
print(Ellyb.System:FormatSystemKeyboardShortcut("Ctrl", "Alt", "V")
-- On Windows: Ctrl + Alt + V
-- On macOS: Command-Option-V
```