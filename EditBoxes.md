# Templates

## Ellyb_EditBoxTemplate

This templates provides basic behavior for an EditBox via Frame attributes:

* Read-only: prevents the user from editing an EditBox by giving it a `readOnly` attribute set to `true`.
* Select text on focus: automatically select all text in the EditBox when it gains focus by giving it a `selectTextOnFocus` set to `true`.

```xml
<EditBox inherits="Ellyb_EditBoxTemplate">
    <Attributes>
        <Attribute name="selectTextOnFocus" type="boolean" value="true" />
        <Attribute name="readOnly" type="boolean" value="true" />
    </Attributes>
</EditBox>
```

**Note:** The `Ellyb_EditBoxTemplate` mixin provides easily accessible methods to set the attributes.

```lua
local myEditBox = CreateFrame("EditBox", nil, "Ellyb_EditBoxTemplate");
myEditBox:SetReadOnly();
myEditBox:SetSelectTextOnFocus(false);
```