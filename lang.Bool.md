## Description
Represents a boolean value. Possible values are true and false.

## Inherits
[lang.Object](lang.Object)

## Ability
* [Comparable](Comparable)
* [Serializable](Serializable)

## Constructors

### this()
Constructs default value false.

### this(obj)
If obj == null or obj == false, constructs false. Otherwise true.

```
puts Bool()     // false
puts Bool(null) // false
puts Bool(0)    // true!
```

## Methods and Properties

### op_and(b:[Bool](lang.Bool)):[Bool](lang.Bool)
### op_or(b:[Bool](lang.Bool)):[Bool](lang.Bool)
### op_xor(b:[Bool](lang.Bool)):[Bool](lang.Bool)

Above operators always evaluates right side.
```
def test1()
{
    puts "test1"
    return false
}
def test2()
{
    puts "test2"
    return false
}

if test1() && test2() {}   // test1
if test1() & test2() {}    // test1 test2
```
