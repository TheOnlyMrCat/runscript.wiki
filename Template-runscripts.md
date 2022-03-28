These files are templates. You probably shouldn't be copying them directly into your project. Some details about them will need to be changed, such as the executable name, the path to source files, intermediary build steps, etc. Feel free to add more!

## C/C++ (without Makefile/automake)
Change the file extension depending on which language you're using.

```run
[project:build]
gcc -o executable_name src/*.c

[project:run]
::default-phase build run
./executable_name
```

## C/C++ (Makefile/automake)

```run
[project:build]
make

[project:run]
::default-phase build run
./executable-name
```

## Rust (Cargo)

```run
[project:build]
cargo build

[project:run]
cargo run
```