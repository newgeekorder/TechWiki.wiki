# Rust


## Cargo 
Basic hello world cargo file 
```toml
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

Cargo dependencies file 

```toml
[dependencies]
advapi32-sys = "0.1"
curl = "0.2"
docopt = "0.6"
env_logger = "0.3"
filetime = "0.1"
flate2 = "0.2"
git2 = "0.2"
git2-curl = "0.2"
glob = "0.2"
kernel32-sys = "0.1"
libc = "0.1"
libgit2-sys = "0.2"
log = "0.3"
num_cpus = "0.2"
regex = "0.1"
registry = { path = "src/registry" }
rustc-serialize = "0.3"
semver = "0.1"
tar = { version = "0.2", features = ["nightly"] }
term = "0.2"
threadpool = "0.1"
time = "0.1"
toml = "0.1"
url = "0.2"
winapi = "0.1"

[dev-dependencies]
tempdir = "0.3"
hamcrest = { git = "https://github.com/carllerche/hamcrest-rust.git" }
bufstream = "0.1"
filetime = "0.1"
```

Creating a new Cargo executable folder 
```console
 cargo new hello_world --bin
```

## Rust Variables 
* Rust local variables are, by default, 
* Immutable - meaning that you cannot change their assigned value once give
* Mutability - must be specifically defined 

Basic variable declarations:
```rust
let foo = 5
```
and for mutable variables 

```rust 
let mut foo = 5;
foo = 6;
```

- rust compiler infers the type of of the declaration however explicit typing can be also provided

```rust
let x: int = 5;      // int 
let y: bool = false; // boolean 
let z: char = 'x';   // char
```
Other primitives include 
- i8, i16, i32, i64    - integer sizes 
- u8, u16, u32, u64    - unsigned integers
- isize, usize         - size depends on the size of a pointer of the underlying machine, signed or not
- f32, f64             - floating point integers

### Arrays and Slices 
```rust 
let a = [1, 2, 3]; // a: [i32; 3]
let mut m = [1, 2, 3]; // m: [i32; 3]
```

Short hand to initialize an array size, create an array of size 20 will be initialized to 0:
```
let a = [0; 20]; // a: [i32; 20]
```

**Slices** A ‘slice’ is a reference to (or “view” into) another data structure. They are useful for allowing safe, efficient access to a portion of an array without copying.

```rust 
let a = [0, 1, 2, 3, 4];
let middle = &a[1..4]; // A slice of a: just the elements 1, 2, and 3
let complete = &a[..]; // A slice containing all of the elements in a
```

## Strings 
the **str** is the most primitive string type

Rust also has a string Object 


```rust
let s = "Hello, world.";
```
A rust string buffer: 
```rust
let mut s = String::new();               // string buffer
let mut s = String::with_capacity(10);   // fixed size
let s = String::from_str("hello");       // create string object from string literal
```

* rust [string object](http://doc.rust-lang.org/std/string/struct.String.html) has a number of the usual expected methods including:
   * eq
   * push 
   * len
   * contains

## Functions 

Rust functions are pretty standard compared with other languages 

```rust 
fn foo(v: T) { 
```
The key aspect is around the Rust memory management where the parameters passed may be 
- copied and owned by the function 
```rust 
fn foo(v: T) { 
```
- shared by the calling code and thememory borrowed 
``` rust 
fn foo(v: &T) { 
```
- borrowed by the function and allowed to mutate it 
```rust 
fn foo(v: &mut T) {
```

## Modules and Paths 

The **mod** keyword is used to manage module scope: 

```rust
mod a {
    pub fn foo() {}
}
mod b {
    pub fn foo() {
        super::a::foo(); // call a's foo function
    }
}
```
- and the keyword **super** is used to begin resolution relative to the parent module

Module references 
```rust
x;
x::y::z;
```

## Threading 


## Links and References 
* [Rust Primitives](http://doc.rust-lang.org/std/primitive.str.html)
* [[Rust Std Library]](http://static.rust-lang.org/doc/master/std/index.html) package 
* [Rust Language Refernece](http://doc.rust-lang.org/reference.html)
* [Rust Playpen](https://play.rust-lang.org)
* [Rust Tutorial with Java Versions]](https://aml3.github.io/RustTutorial/html/01.html)