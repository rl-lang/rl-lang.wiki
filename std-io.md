# rl stdlib reference

## std::io

functions for input and output

### `input()`

read a line from stdin

```rl
get std::io::input

dec str name = input()
```

### `input(prompt)`

prints prompt and reads a line from stdin

```rl
get std::io::input

dec str name = input("enter your name: ")
```