## makeReadOnly(editBox)

Makes an EditBox read-only. Hooks the `OnTextChanged` script and prevents changes made by the user to the text.

```lua
Ellyb.EditBoxes.makeReadOnly(MyEditBox)
MyEditBox:SetText("Pouic") -- We can still programmatically change the text, only user changes are prevented
```

## selectAllTextOnFocus(editBox)

Hooks the `OnEditFocusGained` script to automatically select the EditBox's text when it gains focus.

```lua
Ellyb.EditBoxes.selectAllTextOnFocus(MyEditBox)
```

## looseFocusOnEscape(editBox)

Hooks the `OnEscapePressed` script to lose the focus when the escape key is pressed.

```lua
Ellyb.EditBoxes.looseFocusOnEscape(MyEditBox)
```

## setupTabKeyNavigation(...)

Setup keyboard navigation inside a list of EditBoxes using the tab key to go forward and shift-tab to go backward. The navigation cycles through, pressing the tab key while focusing the last EditBox in the list will give focus to the first EditBox in the list.

```lua
Ellyb.EditBoxes.setupTabKeyNavigation(MyEditBox, MyOtherEditBox, MyThirdEditBox, MyLastEditBox)
```