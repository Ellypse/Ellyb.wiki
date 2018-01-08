## `Popups:OpenURL(url, customText, customShortcutInstructions)`

Opens a popup with an auto-focused EditBox that will contains the URL and indications for copy-pasting that URL in a browser. A customText can be provided, to display before the copy-pasting indications (none is provided by default).

CustomShortcutInstructions can be provided to override the default one. Note that the correct keyboard shortcuts for the user's system will be passed as formatting options.

> *Default shortcut instructions:*  
> You can copy this link by using the %s keyboard shortcut and then paste the link inside your browser using the %s shortcut.

```lua
Popups:OpenURL("http://curse.totalrp3.info", "Download Total RP 3 here:")
```