# Rust


## Cargo 

```json
[package]
name = "hello_world"
version ="0.0.1"
author = ["richard"]

[lib]
name="hello"
test = true
plugin = false

[[bin]]
name = "hello"
path = "src/hello.rs"
```