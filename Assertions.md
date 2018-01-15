All of Assertions functions are used to check that something is conform to a specified rule. They will return true if the rule is true or false if it isn't. If it isn't, an error message will be generated using the information provided as a second return value. This is so the Assertions functions can be used in an `assert()` statement. The name of the variable has to be provided so that the error message generated is actually helpful.

**Note: The assertions are actually only run if `Ellyb:IsDebugModeEnabled()` is true. When your instance of the library is not in debug mode (used `Ellyb:SetDebugMode(false)`) the assertions will be skipped and will always return true, to limit potential overhead.** 

**This means you cannot rely on these assertions to check things as a routine!**

## isType(variable, expectedType, variableName)

Check if a variable is of the expected type. It can check the type of UI Widget too.

```lua
assert(Ellyb.Assertions.isType(myVar, "string", "myVar"));
assert(Ellyb.Assertions.isType(myFrame, "Button", "myFrame"));
```

## isOfTypes(variable, expectedTypes, variableName)

Check if a variable is of one of the expected types.

```lua
assert(Ellyb.Assertions.isType(myVar, {"string", "number", "table"}, "myVar"));
assert(Ellyb.Assertions.isType(myFrame, {"Button", "Texture", "Slider"}, "myFrame"));
```

## isNotNil(variable, variableName)

Check if a variable is not nil.

```lua
assert(Ellyb.Assertions.isNotNil(myVar, "myVar"));
```

## isNotEmpty(variable, variableName)

Check if a variable is not empty. This means `nil`, an empty string `""` or an empty table `{}`.

```lua
assert(Ellyb.Assertions.isNotEmpty(myTable, "myTable"));
```