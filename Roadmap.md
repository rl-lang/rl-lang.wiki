# Roadmap

## v0.1.2
- [x] statically typed interpreter
- [x] variables and constants (`dec`, `CONST`)
- [x] all primitive types (`int`, `float`, `bool`, `string`, `char`, `null`)
- [x] typed arrays with index access and mutation
- [x] control flow (`if`, `else if`, `else`, `while`, `break`, `continue`)
- [x] for loops (C-style, range, iterable)
- [x] functions with return types
- [x] first-class functions and lambdas (closures)
- [x] import system (`get`, `get from`, file imports)
- [x] TUI REPL (ratatui, syntax highlighting, multiline, history, commands)
- [x] `std::math` - full math library
- [x] `std::math::consts` - math constants
- [x] `std::display` - print, println, len
- [x] `std::io` - input
- [x] `std::array` - push, pop, insert, remove, reverse, sort, concat, unique, sum, product, min_of, max_of, first, last, is_empty, fill, range, slice, contains, index_of, count, flatten
- [x] `std::str` - string manipulation
- [x] `std::types` - type conversion and inspection
- [x] ariadne error reporting with spans
- [x] VS Code syntax highlight extension
- [x] tree-sitter grammar
- [x] `rl new` / `rl dev` / `rl check` / `rl docs` CLI commands
- [x] Criterion benchmarks
- [x] LSP skeleton (diagnostics only)
- [x] small roadmap

## v0.1.3 - current
- [ ] higher-order array functions (`map`, `filter`, `reduce`, `any`, `all`, `find`, `sort_by`)
- [ ] string interpolation
- [ ] bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`)
- [ ] tuples
- [ ] `std::array::zip` (requires tuples)
- [ ] `std::fs` - file read/write, path ops, directory listing
- [ ] `std::random` - rand_int, rand_float, rand_bool, rand_choice, shuffle, seed
- [ ] `std::time` - now, elapsed, year/month/day, utc_now
- [ ] better error messages (did you mean, type hints)
- [ ] LSP: hover, completions, diagnostics

## long term
- [ ] structs (named fields, methods)
- [ ] enums (ADTs)
- [ ] `match` expression
- [ ] optional chaining / null-safe access (`?.`)
- [ ] `std::env` - environment variables, args
- [ ] `std::process` - exec, pid, sleep
- [ ] `std::path` - path_join, path_parent, path_filename, path_absolute
- [ ] LSP: go-to-definition, rename, find references
- [ ] `rl fmt` - formatter
- [ ] package / module system
- [ ] bytecode VM (`vm` feature)
- [ ] Cranelift JIT backend (`cranelift` feature)
- [ ] WASM target
- [ ] persistent REPL history file