Cursor management API.

## SetIcon(cursorTexture, x, y)

Set the texture of the icon attached to the cursor. The icon will be shown and will follow the cursor.

```lua
Ellyb.Cursor:SetIcon("Interface\\CURSOR\\WorkOrders", 30, -3);
```

## ClearIcon()

Clear the texture of the icon attached to the cursor. The icon will be hidden and the frame will stop tracking the cursor.

```lua
Ellyb.Cursor:ClearIcon();
```

## Cursor:HideOnUnitChanged()

Indicates that the cursor should hide as soon as the unit under the cursor changed.

```lua
Ellyb.Cursor:HideOnUnitChanged();
```

## OnUnitRightClicked(callback)

Register a callback that will be called when the user right-clicks a unit. The system will handle the difference between a click and a short drag and that the user is still targeting the unit. The callback will receive the `unitID` in the form of `"PlayerName-ServerName"`, but the unit will also be targeted and available via `"target"`.

```lua
Ellyb.Cursor:OnUnitRightClicked(function(unitID)
    TRP3_API.register.openPageByUnitID(unitID);
end)
```