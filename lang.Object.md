## Description
Base of all classes. User-defined class inherits this class automatically.

## Inherits

## Ability

## Constructors

## Method and Properties

### empty:[Bool](lang.Bool)
If object is a container, returns true it has no elements.
If object is not a container, returns true its value is interpreted as zero.
Otherwise returns true.

### hash:[Int](lang.Int)

### to_str(format:[Str](lang.Str) = null, lc:[Locale](lang.Locale) = null)
Converts object to a string.
Default implementation is "TypeName(#HexHashValue)"