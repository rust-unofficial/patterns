# Builder

## Description

Construct an object with calls to a builder helper.

## Example

```rust
#[derive(Debug, PartialEq)]
pub struct Phone {
    number: String,
    code: String,
}

impl Phone {
    pub fn builder(number: String) -> PhoneBuilder {
        PhoneBuilder { number, code: None }
    }
}

pub struct PhoneBuilder {
    // required
    number: String,
    // optional, builder will provide default
    code: Option<String>,
}

impl PhoneBuilder {
    pub fn code(mut self, code: String) -> PhoneBuilder {
        self.code = Some(code);
        self
    }

    // If we can get away with not consuming the Builder here, that is an
    // advantage. It means we can use the PhoneBuilder as a template for constructing
    // many Phones.
    pub fn build(self) -> Phone {
        Phone {
            number: self.number,
            code: self.code.unwrap_or_else(|| String::from("1")),
        }
    }
}

#[test]
fn builder_test() {
    let phone = Phone::builder(String::from("555-0148")).build();
    assert_eq!(
        phone,
        Phone {
            code: String::from("1"),
            number: String::from("555-0148"),
        }
    );

    let phone = Phone::builder(String::from("523 592 533"))
        .code(String::from("48"))
        .build();
    assert_eq!(
        phone,
        Phone {
            code: String::from("48"),
            number: String::from("523 592 533"),
        }
    );
}
```

## Motivation

Useful when you would otherwise require many constructors or where construction
has side effects.

## Advantages

Separates methods for building from other methods.

Prevents proliferation of constructors.

Can be used for one-liner initialisation as well as more complex construction.

When you add new fields to the target struct, you can update the builder to
leave client code backwards compatible.

## Disadvantages

More complex than creating a struct object directly, or a simple constructor
function.

## Discussion

This pattern is seen more frequently in Rust (and for simpler objects) than in
many other languages because Rust lacks overloading and default values for
function parameters. Since you can only have a single method with a given name,
having multiple constructors is less nice in Rust than in C++, Java, or others.

This pattern is often used where the builder object is useful in its own right,
rather than being just a builder. For example, see
[`std::process::Command`](https://doc.rust-lang.org/std/process/struct.Command.html)
is a builder for
[`Child`](https://doc.rust-lang.org/std/process/struct.Child.html) (a process).
In these cases, the `T` and `TBuilder` naming pattern is not used.

The example takes and returns the builder by value. It is often more ergonomic
(and more efficient) to take and return the builder as a mutable reference. The
borrow checker makes this work naturally. This approach has the advantage that
one can write code like

```rust,ignore
let mut builder = Phone::builder(String::from("123-456"));
builder.code(String::from("22"));
builder.foo(44);
let phone = builder.build();
```

as well as the
`Phone::builder(String::from("123-456")).code(String::from("22")).foo(44).build()`
style.

## See also

- [Description in the style guide](https://web.archive.org/web/20210104103100/https://doc.rust-lang.org/1.12.0/style/ownership/builders.html)
- [derive_builder](https://crates.io/crates/derive_builder), a crate for
  automatically implementing this pattern while avoiding the boilerplate.
- [Constructor pattern](../../idioms/ctor.md) for when construction is simpler.
- [Builder pattern (wikipedia)](https://en.wikipedia.org/wiki/Builder_pattern)
- [Construction of complex values](https://web.archive.org/web/20210104103000/https://rust-lang.github.io/api-guidelines/type-safety.html#c-builder)
