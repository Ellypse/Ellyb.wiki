The Color model provides methods to handle colors and colored text.

# Constructor

## Color(red, green, blue[, alpha]) or Color(colorCode) or Color(colorTable)

Constructor. Used to create a new Color.

```lua
local red = Ellyb.Color(1, 0, 0);
local yellow = Ellyb.Color(255, 255, 0);
local grey = Ellyb.Color("#CCC");
local purple = Ellyb.Color({ r = 1, g = 0, b = 1});
```

**Note:** The `Color(red, green, blue[, alpha])` signature accepts values in either a floating point range and a byte value range. The byte value range is deprecated; see [`Color.CreateFromRGBAAsBytes()`](#createfromrgbaasbytesred-green-blue-alpha).

# Static Methods

## CreateFromRGBA(red, green, blue[, alpha])

Constructs a new `Color` instance with the given RGBA values treated as floating point values in the range 0-1.

```lua
local mahogany = Ellyb.Color.CreateFromRGBA(0.75, 0.25, 0);
```

## CreateFromRGBAAsBytes(red, green, blue[, alpha])

Constructs a new `Color` instance with the given RGBA values treated as byte values in the range 0-255.

Unlike the class constructor, this static method is capable of constructing a `Color` correctly when the input values are all equal to 1.

```lua
local malachite = Ellyb.Color.CreateFromRGBAAsBytes(11, 218, 81);
```

## CreateFromHexa(colorCode)

Constructs a new `Color` instance with the given RGBA hexadecimal color code in the form `#RGB`, `#RRGGBB`, or `#RRGGBBAA`.

Any prefixing `#` or present `|c` UI escape sequence will be stripped automatically (see [`ColorManager.hexaToNumber`](https://github.com/Ellypse/Ellyb/wiki/ColorManager#hexatonumberhexadecimalcode)).

```lua
local azure = Ellyb.Color.CreateFromHexa("#0080ff");
```

# Instance Methods

## __tostring()

Get a text representation of the Color: the hexadecimal code of the Color, colored using [UI escape sequences].

```lua
local red = Ellyb.Color(1, 0 ,0);
print(red); -- #FF0000
```

## __call(text)

The Color itself can be called directly as a shortcut to [Color:WrapTextInColorCode(text) 
](#wraptextincolorcodetext)

```lua
local red = Ellyb.Color("#FF0000");
local redText = red("My colored text");
```

## IsEqualTo(colorB)

Check if a color is equal to another color.

```lua
local red = Ellyb.Color("#FF0000");
local otherRed = Ellyb.Color(1, 0, 0);
local blue = Ellyb.Color(0, 0, 1);

red:IsEqualTo(otherRed); -- true
red:IsEqualTo(blue); -- false
```

## GetRed()

Returns the red value of the color.

```lua
local color = Ellyb.Color("#FF0000");
local red = color:GetRed(); -- 1 
```

## GetGreen()

Returns the green value of the color.

```lua
local color = Ellyb.Color("#00FF00");
local green = color:GetGreen(); -- 1 
```

## GetBlue()

Returns the blue value of the color.

```lua
local color = Ellyb.Color("#0000FF");
local blue = color:GetBlue(); -- 1 
```

## GetAlpha()

Returns the alpha value of the color.

```lua
local color = Ellyb.Color("#FF0000");
local alpha = color:GetAlpha(); -- 1 
```

## GetRGB()

Returns the red, green and blue color values.

```lua
local color = Ellyb.Color(123, 202, 198);
local red, green, blue = color:GetRGB(); -- 0.482352941, 0.792156863, 0.776470588  
```

## GetRGBA()

Returns the red, green, blue and alpha color values.

```lua
local color = Ellyb.Color(123, 202, 198);
local red, green, blue, alpha = color:GetRGBA(); -- 0.482352941, 0.792156863, 0.776470588, 1  
```

## GetRGBAsBytes()

Returns the red, green and blue color values using 0-255 based values.

```lua
local color = Ellyb.Color("#C8A2C8");
local red, green, blue = color:GetRGBAsBytes(); -- 200, 162, 200  
```

## GetRGBAAsBytes()

Returns the red, green, blue and alpha color values using 0-255 based values.

```lua
local color = Ellyb.Color("#C8A2C8");
local red, green, blue, alpha = color:GetRGBAAsBytes(); -- 200, 162, 200, 255  
```

## GetRGBTable()

Returns the red, green and blue color values in a table index by r, g and b.

```lua
local color = Ellyb.Color(123, 202, 198);
local rgbTable = color:GetRGBTable(); -- { r = 0.482352941, g = 0.792156863, b = 0.776470588 }
```

## GetRGBATable()

Returns the red, green, blue and alpha color values in a table index by r, g, b and a.

```lua
local color = Ellyb.Color(123, 202, 198, 255);
local rgbaTable = color:GetRGBATable(); -- { r = 0.482352941, g = 0.792156863, b = 0.776470588, a = 1 }
```

## SetRed(red)

Set the red color value.

```lua
local red = Ellyb.Color(0, 0, 0);
red:SetRed(1);
```

## SetGreen(green)

Set the green color value.

```lua
local green = Ellyb.Color(0, 0, 0);
green:SetGreen(1);
```

## SetBlue(blue)

Set the blue color value.

```lua
local blue = Ellyb.Color(0, 0, 0);
blue:SetBlue(1);
```

## SetAlpha(alpha)

Set the alpha color value.

```lua
local alpha = Ellyb.Color(0, 0, 0);
alpha:SetAlpha(0.5);
```

## SetRGBA(red, green, blue, alpha)

Set the red, green, blue and alpha color values.

```lua
local color = Ellyb.Color(0, 0, 0);
color:SetRGBA(0.6, 1, 0.75, 1)
```

## Freeze()

Freeze a Color so that it cannot be mutated in the future. No changes can be made to the Color values, calling setters will silently fail. A color cannot be unfrozen.

_`Color:Freeze()` return the Color itself so that it can be used in a declaration statement._

```lua
local color = Ellyb.Color("#FF0000");
print(color:GetRed()); -- 1
color:SetRed(0.5);
print(color:GetRed()); -- 0.5
color:Freeze();
color:SetRed(0.3);
print(color:GetRed()); -- 0.5
```

## Clone()

Clone a Color, creates a new Color with the same color values. The new color is not frozen and can be mutated.

```lua
local CONSTANT_COLOR = Ellyb.Color("#FF0000"):Freeze();
local myColor = CONSTANT_COLOR:Clone();
myColor:setBlue(1);
```

## GenerateHexadecimalColor([doNotIncludeAlpha])

Generate an hexadecimal color code representing the red, green, blue and alpha values of the Color. By default the code will include the alpha channel as the first hexadecimal code. Pass `true` to the function to remove the alpha value.

```lua
local lilac = Ellyb.Color(200, 162, 200);
print(lilac:GenerateHexadecimalColor()) -- FFC8A2C8
print("#" .. lilac:GenerateHexadecimalColor(true)) -- #C8A2C8
```

## WrapTextInColorCode(text)

Wraps a given text in the [UI escape sequences](http://wowwiki.wikia.com/wiki/UI_escape_sequences#Coloring) necessary to have the text colored with the Color.

_Note: You can call the color directly as a shortcut. See [`__call(text)`](#__calltext)_

```lua
local red = Ellyb.Color(1, 0, 0);
print(red:WrapTextInColorCode("Red text"));
```
