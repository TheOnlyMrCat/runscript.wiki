Runscript syntax is inspired by [TOML](https://toml.io/en/).

A runscript consists of a number of **scripts**, which are associated with a **target** and a **phase**. Scripts are simple shell scripts.

```
[target:build]
make

[target:run]
./a.out
```

//TODO!