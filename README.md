# 📖 Rust JSON Parsing with Serde

A simple Rust project that demonstrates how to parse JSON into strongly typed structs using [Serde](https://serde.rs/) and [serde_json](https://docs.rs/serde_json/).  
It deserializes an `Article` JSON into Rust structs and prints out the first paragraph.

---

## ▶️ Code, Dependencies, Run & Example Output

```bash
# Cargo.toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# Run the program
cargo run

# Example Output
The name of the first paragraph is: starting sentences
