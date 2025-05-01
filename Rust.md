# Rust Examples

Examples demonstrating common tasks and advanced features in Rust. Requires the Rust toolchain (`cargo`).

## Example Sets

*   **[Basic Examples](../blob/main/Rust/basic-examples.md):**
    *   **Covers:** Core I/O (file reading/writing using `std::fs`), JSON handling (`serde`, `serde_json`), command-line argument parsing (`clap`), basic logging (`log`, `env_logger`), and simple asynchronous web requests (`reqwest`, `tokio`).
    *   **View:** [Rust/basic-examples.md](../blob/main/Rust/basic-examples.md)

*   **[Advanced Examples](../blob/main/Rust/advanced-examples.md):**
    *   **Covers:** Concurrency with `tokio` (spawning tasks, `mpsc` channels), advanced error handling (`thiserror` crate), creating custom derive macros, WebSocket communication (`tokio-tungstenite`), advanced pattern matching (guards, destructuring), CPU-bound parallelism (`rayon`), and structured logging (`tracing`).
    *   **View:** [Rust/advanced-examples.md](../blob/main/Rust/advanced-examples.md)

## Snippets

Individual, runnable Rust source files (`.rs`) corresponding to the examples can be found in the [Rust/snippets/](../tree/main/Rust/snippets) directory of the repository. These are listed in the `llm.json` index file. Note that Rust snippets often require external crates listed in comments, which would typically be managed via a `Cargo.toml` file in a real project.