# Command

## Description

The basic idea of the Command pattern is to separate out actions into its own
objects and pass them as parameters.

## Motivation

Suppose we have a sequence of actions or transactions encapsulated as objects.
We want these actions or commands to be executed or invoked in some order later
at different time. These commands may also be triggered as a result of some
event. For example, when a user pushes a button, or on arrival of a data packet.
In addition, these commands might be undoable. This may come in useful for
operations of an editor. We might want to store logs of executed commands so
that we could reapply the changes later if the system crashes.

## Example

Define two database operations `create table` and `add field`. Each of these
operations is a command which knows how to undo the command, e.g., `drop table`
and `remove field`. When a user invokes a database migration operation then each
command is executed in the defined order, and when the user invokes the rollback
operation then the whole set of commands is invoked in reverse order.

## Approach: Using trait objects

We define a common trait which encapsulates our command with two operations
`execute` and `rollback`. All command `structs` must implement this trait.

```rust
pub trait Migration {
    fn execute(&self) -> String;
    fn rollback(&self) -> String;
}

pub struct CreateTable {
    name: String,
}

impl Migration for CreateTable {
    fn execute(&self) -> String {
        format!("create {}", self.name)
    }
    fn rollback(&self) -> String {
        format!("drop {}", self.name)
    }
}

// other Migrations here like AddField ...

struct Schema {
    commands: Vec<Box<dyn Migration>>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }

    fn add_migration(&mut self, cmd: Box<dyn Migration>) {
        self.commands.push(cmd);
    }

    fn execute(&self) -> Vec<String> {
        self.commands.iter().map(|cmd| cmd.execute()).collect()
    }
    fn rollback(&self) -> Vec<String> {
        self.commands
            .iter()
            .rev() // reverse iterator's direction
            .map(|cmd| cmd.rollback())
            .collect()
    }
}

fn main() {
    let mut schema = Schema::new();
    let cmd = CreateTable {
        name: "users".to_string(),
    };
    schema.add_migration(Box::new(cmd));
    let cmd = CreateTable {
        name: "roles".to_string(),
    };
    schema.add_migration(Box::new(cmd));
    assert_eq!(vec!["create users", "create roles"], schema.execute());
    assert_eq!(vec!["drop roles", "drop users"], schema.rollback());
}
```

## Approach: Using function pointers

We could follow another approach by creating each individual command as a
different function and store function pointers to invoke these functions later
at a different time. Since function pointers implement all three traits `Fn`,
`FnMut`, and `FnOnce` we could as well pass and store closures instead of
function pointers.

```rust
type FnPtr = fn() -> String;
struct Command {
    execute: FnPtr,
    rollback: FnPtr,
}

struct Schema {
    commands: Vec<Command>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }
    fn add_migration(&mut self, execute: FnPtr, rollback: FnPtr) {
        self.commands.push(Command { execute, rollback });
    }
    fn execute(&self) -> Vec<String> {
        self.commands.iter().map(|cmd| (cmd.execute)()).collect()
    }
    fn rollback(&self) -> Vec<String> {
        self.commands
            .iter()
            .rev()
            .map(|cmd| (cmd.rollback)())
            .collect()
    }
}

fn add_roles_table() -> String {
    "create roles".to_string()
}

fn remove_roles_table() -> String {
    "drop roles".to_string()
}

// other functions here like add_user_name_field ...

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create users".to_string(), || "drop users".to_string());
    schema.add_migration(add_roles_table, remove_roles_table);
    assert_eq!(vec!["create users", "create roles"], schema.execute());
    assert_eq!(vec!["drop roles", "drop users"], schema.rollback());
}
```

## Approach: Using `Fn` trait objects

Finally, instead of defining a common command trait we could store each command
implementing the `Fn` trait separately in vectors.

```rust
type Migration = Box<dyn Fn() -> String>;

struct Schema {
    executes: Vec<Migration>,
    rollbacks: Vec<Migration>,
}

impl Schema {
    fn new() -> Self {
        Self {
            executes: vec![],
            rollbacks: vec![],
        }
    }
    fn add_migration<E, R>(&mut self, execute: E, rollback: R)
    where
        E: Fn() -> String + 'static,
        R: Fn() -> String + 'static,
    {
        self.executes.push(Box::new(execute));
        self.rollbacks.push(Box::new(rollback));
    }
    fn execute(&self) -> Vec<String> {
        self.executes.iter().map(|cmd| cmd()).collect()
    }
    fn rollback(&self) -> Vec<String> {
        self.rollbacks.iter().rev().map(|cmd| cmd()).collect()
    }
}

fn add_table(name: &str) -> impl Fn() -> String {
    move || format!("create {}", name)
}

fn remove_table(name: &str) -> impl Fn() -> String {
    move || format!("drop {}", name)
}

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create users".to_string(), || "drop users".to_string());
    schema.add_migration(add_table("roles"), remove_table("roles"));
    assert_eq!(vec!["create users", "create roles"], schema.execute());
    assert_eq!(vec!["drop roles", "drop users"], schema.rollback());
}
```

## Discussion

If our commands are small and may be defined as functions or passed as a closure
then using function pointers might be preferable since it does not exploit
dynamic dispatch. But if our command is a whole struct with a bunch of functions
and variables defined as separated module then using trait objects would be more
suitable. A case of application can be found in [`actix`](https://actix.rs/),
which uses trait objects when it registers a handler function for routes. In
case of using `Fn` trait objects we can create and use commands in the same way
as we used in case of function pointers.

As performance, there is always a trade-off between performance and code
simplicity and organisation. Static dispatch gives faster performance, while
dynamic dispatch provides flexibility when we structure our application.

## See also

- [Command pattern](https://en.wikipedia.org/wiki/Command_pattern)

- [Another example for the `command` pattern](https://web.archive.org/web/20210223131236/https://chercher.tech/rust/command-design-pattern-rust)
