
## C linking 
```rust 
#[link(name = "c")]
extern {
    static mut errno: c_int;
}
```