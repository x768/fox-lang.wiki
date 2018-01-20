## Functions

### clamp(result, lower, upper):*
```
puts clamp(3, 1, 10)  // 3
puts clamp(-1, 1, 10) // 1
puts clamp(14, 1, 10) // 10

puts clamp(3.2, 1, 10) // TypeError
puts clamp(Complex(2), Complex(1), Complex(10)) // Error:op_cmp not defined
```

### min(...):*
### max(...):*
```
puts max(1, 3, 6) // 6
puts min(Date(2010, 1, 1), Date(2012, 10, 2)) // Date(2010, 1, 1)
```

### typeof(obj):[Class](lang.Class)
Returns object's type.
```
puts typeof(0)      // Int
puts typeof([])     // List
puts typeof(Int)    // Class
puts typeof(typeof) // Function
```

## Constants

### ARGV:[Map](lang.Map)
Command line arguments.
```
$ fox test.fox a b c

puts ARGV // ["a", "b", "c"]
```

### ENV:[Map](lang.Map)
Environment variables.
```
puts ENV["PATH"]
```

### PROP:[Map](lang.Map)
Operating system and fox executable information.
```
puts PROP.arch_bits // 32 or 64
puts PROP.home      // fox executable home directory (File class)
puts PROP.mode      // "CL", "CGI" or "GUI"
puts PROP.platform  // "POSIX", "WIN" or "OSX"
puts PROP.version   // version as List of 3 integers
```
