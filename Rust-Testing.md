Out of the box Rust supports testing by annotating a function with 

```rust 
#[test]
fn it_works() {
}
```
this is picked up by cargo when running 

```bash
cargo test 
```