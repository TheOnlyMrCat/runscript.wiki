These files are templates. You probably shouldn't be copying them directly into your project. Some details about them will need to be changed, such as the executable name, the path to source files, intermediary build steps, etc. Feel free to add more!

## C/C++ (without Makefile/automake)
Change the file extension depending on which language you're using.

```run
#- b
gcc -o executable_name src/*.c
#/

#- r
./executable_name
#/
```

## C/C++ (Makefile/automake)

```run
#- b
make
#/

#- r
./executable-name
#/
```

## Rust (Cargo)

```run
#- b!
cargo build
#/

#-
cargo run
#/
```