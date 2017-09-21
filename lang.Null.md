## Description
Represents only null.

## Inherits
[lang.Object](lang.Object)

## Ability
* [Comparable](Comparable)
* [Serializable](Serializable)

## Constructors

### this()
Constructs null.

```
puts null   // null
puts Null   // lang.Null
puts Null() // null
```

## Methods and Properties

### op_cmp(r:[Null](lang.Null)):[Bool](lang.Bool)
Always returns true.

```
def func(arg)
{
  // Wrong code, if arg is not null, causes TypeError
  if arg == null {
    puts "arg is null"
  }
  // You means that?
  if !arg {
    puts "arg is null (or false)"
  }
}
```
