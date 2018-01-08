Cursor management API.

## `Cursor:SetIcon(cursorTexture, x, y)`

Set the texture of the icon attached to the cursor. The icon will be shown and will follow the cursor.

```lua
Cursor:SetIcon("Interface\\CURSOR\\WorkOrders", 30, -3);
```

## `Cursor:ClearIcon()`

Clear the texture of the icon attached to the cursor. The icon will be hidden and the frame will stop tracking the cursor.

```lua
Cursor:ClearIcon();
```

## `Cursor:HideOnUnitChanged()`

Indicates that the cursor should hide as soon as the unit under the cursor changed.

```lua
Cursor:HideOnUnitChanged();
```

## `Cursor:OnUnitRightClicked(callback)`

Register a callback that will be called when the user right-click a unit. The system will handle the difference between a click and a short drag and that the user is still targeting the unit. The callback will receive the `unitID` in the form of `"PlayerName-ServerName"`, but the unit will also be targeted and available via `"target"`.

```lua
Cursor:OnUnitRightClicked(function(unitID)
    TRP3_API.register.openPageByUnitID(unitID);
end)
```