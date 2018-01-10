The ColorManager provides helper functions to manipulate or get color values.

## convertColorBytesToBits(red, green, blue, [alpha])

Converts a set of RGBA color values from a 0-255 based value to a 0-1 based value.

```lua
local red, green, blue, alpha = 123, 202, 198;
red, green, blue = ColorManager.convertColorBytesToBits(red, green, blue); -- 0.482352941, 0.792156863, 0.776470588 
```

## hexaToNumber(hexadecimalCode)

Converts a hexadecimal code from a string into RGBA values.

```lua
local red, green, blue, alpha = ColorManager.hexaToNumber("#CCAABB");
local red, green, blue, alpha = ColorManager.hexaToNumber("|cffaaccbb");
local red, green, blue, alpha = ColorManager.hexaToNumber("FFF");
```

## getClassColor(class)

Get the [Color] corresponding to the given class.

```lua
local demonHunterColor = ColorManager.getClassColor("DEMONHUNTER");
```

## getChatColorForChannel(channel)

Get the [Color] associated with a chat channel.

```lua
local whispersColor = ColorManager.getChatColorForChannel("WHISPER");
```

# Color constants

The ColorManager stores [Color] constants for quick usage.

## Basic colors

- ![#FF0000](https://placehold.it/15/FF0000/000000?text=+) `ColorManager.RED`
- ![#FF9900](https://placehold.it/15/FF9900/000000?text=+) `ColorManager.ORANGE` 
- ![#FFBF00](https://placehold.it/15/FFBF00/000000?text=+) `ColorManager.YELLOW` 
- ![#00FF00](https://placehold.it/15/00FF00/000000?text=+) `ColorManager.GREEN` 
- ![#00FFFF](https://placehold.it/15/00FFFF/000000?text=+) `ColorManager.CYAN` 
- ![#0000FF](https://placehold.it/15/0000FF/000000?text=+) `ColorManager.BLUE` 
- ![#8000FF](https://placehold.it/15/8000FF/000000?text=+) `ColorManager.PURPLE` 
- ![#FF00FF](https://placehold.it/15/FF00FF/000000?text=+) `ColorManager.PINK` 
- ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+) `ColorManager.WHITE` 
- ![#CCCCCC](https://placehold.it/15/CCCCCC/000000?text=+) `ColorManager.GREY` 
- ![#000000](https://placehold.it/15/000000/000000?text=+) `ColorManager.BLACK`

## Class colors

- ![#abd473](https://placehold.it/15/abd473/000000?text=+) `ColorManager.HUNTER`
- ![#8788ee](https://placehold.it/15/8788ee/000000?text=+) `ColorManager.WARLOCK`
- ![#ffffff](https://placehold.it/15/ffffff/000000?text=+) `ColorManager.PRIEST`
- ![#f58cba](https://placehold.it/15/f58cba/000000?text=+) `ColorManager.PALADIN`
- ![#3fc7eb](https://placehold.it/15/3fc7eb/000000?text=+) `ColorManager.MAGE`
- ![#fff569](https://placehold.it/15/fff569/000000?text=+) `ColorManager.ROGUE`
- ![#ff7d0a](https://placehold.it/15/ff7d0a/000000?text=+) `ColorManager.DRUID`
- ![#0070de](https://placehold.it/15/0070de/000000?text=+) `ColorManager.SHAMAN`
- ![#c79c6e](https://placehold.it/15/c79c6e/000000?text=+) `ColorManager.WARRIOR`
- ![#c41f3b](https://placehold.it/15/c41f3b/000000?text=+) `ColorManager.DEATHKNIGHT`
- ![#00ff96](https://placehold.it/15/00ff96/000000?text=+) `ColorManager.MONK`
- ![#a330c9](https://placehold.it/15/a330c9/000000?text=+) `ColorManager.DEMONHUNTER` 

## Brand colors

- ![#1da1f2](https://placehold.it/15/1da1f2/000000?text=+) `ColorManager.TWITTER`
- ![#82c5ff](https://placehold.it/15/82c5ff/000000?text=+) `ColorManager.BATTLE_NET` 

## Item quality colors

- ![#A8A8A8](https://placehold.it/15/A8A8A8/000000?text=+) `ColorManager.ITEM_POOR`
- ![#F2F2F2](https://placehold.it/15/F2F2F2/000000?text=+) `ColorManager.ITEM_COMMON`
- ![#15B300](https://placehold.it/15/15B300/000000?text=+) `ColorManager.ITEM_UNCOMMON`
- ![#0091F2](https://placehold.it/15/0091F2/000000?text=+) `ColorManager.ITEM_RARE`
- ![#C845FA](https://placehold.it/15/C845FA/000000?text=+) `ColorManager.ITEM_EPIC`
- ![#FF8000](https://placehold.it/15/FF8000/000000?text=+) `ColorManager.ITEM_LEGENDARY`
- ![#E6CC80](https://placehold.it/15/E6CC80/000000?text=+) `ColorManager.ITEM_ARTIFACT`
- ![#00CCFF](https://placehold.it/15/00CCFF/000000?text=+) `ColorManager.ITEM_HEIRLOOM`
- ![#00CCFF](https://placehold.it/15/00CCFF/000000?text=+) `ColorManager.ITEM_WOW_TOKEN`

## Faction colors

- ![#4A54E8](https://placehold.it/15/4A54E8/000000?text=+) `ColorManager.ALLIANCE`
- ![#E50D12](https://placehold.it/15/E50D12/000000?text=+) `ColorManager.HORDE`

[Color]: https://github.com/Ellypse/Ellyb/wiki/Color