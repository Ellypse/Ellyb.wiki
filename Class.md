# Ellyb.Class

The Class module uses the [middleclass] library to instantiate fake classes to emulate object-oriented programming using Lua tables with pre-defined meta-tables and methods.

You can find [the complete middleclass documentation here](https://github.com/kikito/middleclass/wiki). This documentation will only go over the basics.

## Class(name, [super])

### Basic usage

Creates a new class.

```lua
local Animal = Ellyb.Class("Animal")
local cow = Animal()
```

### Inheritance and polymorphism

A new class can inherit an existing class, that should be passed as a second argument.

```lua
local Cat = Ellyb.Class("Cat", Animal)
local pouic = Cat()
print(pouic.isInstanceOf(Animal)) -- true
```

### Private properties

On top of what [middleclass] provides, Ellyb also creates a weak table, returned as a second argument. This weak table can be used to emulate private properties by storing the instance's properties inside it, using the instance itself as the key to the table. Since the table is weak, the private properties will be garbage collected when the instance itself is collected.

```lua
local Animal, _private = Ellyb.Class("Animal")

function Animal:initialize()
  _private[self] = {} -- Create a new table for this instance in the _private table
  _private[self].lives = 1
end

function Animal:GetLives()
  return _private[self].lives
end
```

# Class "static" methods

Your class will have a few static methods defined by [middleclass].

## new(...)

Creates a new instance of your class, passing the arguments to the [`initialize()`](#initialize) method.

```lua
local Cat = Ellyb.Class("Cat")
local pouic = Cat:new("pouic")
```

## __call(...)

The new class can be called directly thanks to the `__call` meta-method. It is a shortcut for `:new(...)`.

```lua
local Cat = Ellyb.Class("Cat")
local pouic = Cat("pouic") -- Same as using Cat:new("pouic")
```

## subclass(name)

Creates a new class that subclasses (inherits) the current class. Equivalent of calling [Class()](#classname-super) with the current class as super.

```lua
local Animal = Ellyb.Class("Animal")
local Cat = Animal:subclass("Cat") -- Same as calling Ellyb.Class("Cat", Animal)
```

## subclassed(otherClass)

Method called when a new class subclasses (inherits) the current class. You can override this method to define a specific behaviour.

```lua
local Animal, _private = Ellyb.Class("Animal")

function Animal:initialize()
  _private[self] = {}
  _private[self].primal = true
end

function Animal:subclassed(sub)
  _private[self].primal = false
end
```

## isSubclassOf(class)

Returns true if the class subclasses (inherits) the given class.

```lua
local Animal = Ellyb.Class("Animal")
local Feline = Ellyb.Class("Feline", Animal)
local Cat = Ellyb.Class("Cat", Feline)
print(Cat:isSubclassOf("Feline")) -- true
print(Cat:isSubclassOf("Animal")) -- true
```

## include(...)

Includes given mixins into the class.

```lua
local DomesticatedMixin = {
  call = function()
    ...
  end
}

local Cat = Ellyb.Class("Cat", Animal)
Cat:include(DomesticatedMixin)
Cat:call()
```

# Instance methods

New instances created for your class are given a few basic methods.

## initialize(...)

This is the constructor, it will be called when a new instance of the class is created. Override the methods to create your own constructor. This is typically where you would want to initialize your `_private` table.

```lua
local Cat, _private = Ellyb.Class("Cat")

function Cat:initialize()
  _private[self] = {}
  _private[self].lives = 9
end
```

## isInstanceOf(class)

Returns true if the object is an instance of the given class.

```lua
local Cat = Ellyb.Class("Cat", Animal)
local pouic = Cat()
print(pouic:isInstanceOf(Cat)) -- true
print(pouic:isInstanceOf(Animal)) -- true
```

## __tostring()

You can override this method to define a custom `__tostring()` for your class.

```lua
local Cat = Ellyb.Class("Cat")
local pouic = Cat()
print(pouic) -- "instance of Cat"
```

[middleclass]: https://github.com/kikito/middleclass