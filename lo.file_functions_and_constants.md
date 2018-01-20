## Functions

### fopen(filename:[Str](lang.Str), \[mode:[Str](lang.Str)\]):[Utf8IO](io.Utf8IO)
Opens textfile as UTF-8 encoding.
```
let src = fopen("src.txt") // read mode
let dst = fopen("dst.txt", "w")

for line in src {
    dst.puts line
}
```

## Constants