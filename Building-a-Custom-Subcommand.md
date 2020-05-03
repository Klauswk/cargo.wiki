Building a Custom Subcommand
=============================

An First example
-----------------------------

As explained in the [Third party cargo subcommands](https://github.com/rust-lang/cargo/wiki/Third-party-cargo-subcommands) cargo uses a translation in form of `cargo (?<command>[^ ]+)` to invoke a program named `cargo-${command}`.

Let's write a simple subcommand to explain this concept.

First, subcommand are simple programs write in any language, it doesn't need to be write in rust itself, this can be show in the following example, building a subcommand to open the rust docs in the browser using a shell script.

```
#!/bin/bash
xdg-open https://www.rust-lang.org/learn
```

and lets name it, cargo-open-docs (without the .sh extension), give it the run permission using `chmod +x cargo-open-docs`, and move it either to your path, or your local `.cargo/bin/` folder.

We can run `cargo open-docs` and voila! It will automatic open the documentantion as we expected!

Congratulations! You just build your first subcommand!

Now, that we understand how it works, we can build our first subcommand using rust.

Building using rust lang
-----------------------------

For build a subcommand using the rust lang, we may use any existent program, but for the simplicity, we will create a new project.

Start by creating a new rust bin project, running `cargo new cargo-crate-version`, the objective of this create is to show its current version in console, but feel free to extend it to search any crate and show its the latest version!

Move to the newly created folder, called cargo-crate-version, and run `cargo run`, to make sure your cargo is working properly before we move forward, it should show `Hello, world!`.

In the src/main.rs we should have the following content by default:

```rust
fn main() {
    println!("Hello, world!");
}
```

Change its content to:

```rust

fn main() {
    let package_name = env!("CARGO_PKG_NAME");

    let version = format!(
		"{}.{}.{}{}",
		env!("CARGO_PKG_VERSION_MAJOR"),
		env!("CARGO_PKG_VERSION_MINOR"),
		env!("CARGO_PKG_VERSION_PATCH"),
		option_env!("CARGO_PKG_VERSION_PRE").unwrap_or("")
    );
    
    println!("The current {} package version is {}",package_name, version);
}

```

Okay, we have our base program, we can either move it to the `PATH` or `.cargo/bin/` folder, but lets use cargo to install itself.

Cargo can install any programa using it's `cargo install package` command, but since we are running a local package, we need to slight change their params, run `cargo install --path .` in the `cargo-crate-version` folder, this should build and move the program to `.cargo/bin/`, we may now run, `cargo crate-version`, and the we have our brand new subcommand in place!

Conclusion
-----------------------------
This short tutorial we manage to get you in the basic subcommand implementation in rust.

For more advance implementation, check the [Third party cargo subcommands](https://github.com/rust-lang/cargo/wiki/Third-party-cargo-subcommands)
