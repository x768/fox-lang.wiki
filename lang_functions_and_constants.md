## Functions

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
