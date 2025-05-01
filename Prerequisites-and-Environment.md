# Prerequisites and Environment

This page outlines the general environment assumptions and specific prerequisites for running the code examples in this library.

- Examples are generally developed and tested on **macOS** or **Linux** environments. Compatibility with Windows may vary, especially for shell scripts.

- **Python:**
    - Assumes **Python 3** (specifically 3.8+ for some newer features, but most should work on 3.6+).
    - Standard library modules (`os`, `pathlib`, `json`, `csv`, `logging`, `argparse`, `collections`, `datetime`) are used extensively.
    - External libraries needed for specific snippets (`requests`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `pyyaml`, `sqlalchemy`, `memory_profiler`, `joblib`, `pyarrow`, `aiohttp`, `matplotlib`) should be installed via `pip`. Check the import statements in individual snippets.

- **Shell Scripting:**
    - Primarily targets **`bash`**. Version 4.0 or higher is recommended for features like associative arrays. Basic POSIX `sh` might work for simpler scripts.
    - Relies on common command-line utilities typically available on Unix-like systems: `grep`, `sed`, `awk`, `find`, `xargs`, `sort`, `uniq`, `cut`, `basename`, `dirname`, `mktemp`, `curl`.
    - Advanced examples may require specific tools to be installed:
        - `jq`: For processing JSON.
        - `parallel` (GNU Parallel): For parallel execution.
        - `psql` (or other DB clients like `mysql`): For database interaction examples.
        - Cloud CLIs (`aws`, `gcloud`, `az`): For cloud automation examples (requires configuration).
        - `flock`: For file locking examples (usually available on Linux).

- **SQL:**
    - Examples aim for **ANSI SQL** compliance where possible.
    - **Crucially, syntax for specific functions (dates, JSON, arrays, window functions, DDL types, constraints) varies significantly between database systems.**
    - Always test and adapt queries for your target system (e.g., PostgreSQL, MySQL, SQL Server, Oracle, SQLite, BigQuery, Snowflake). Notes within the examples often highlight potential dialect differences.

- **Rust:**
    - Requires the **Rust compiler (`rustc`)** and the **package manager (`cargo`)** installed. You can get these from [rustup.rs](https://rustup.rs/).
    - Examples use various external libraries (**crates**) like `serde`, `serde_json`, `tokio`, `reqwest`, `clap`, `log`, `env_logger`, `thiserror`, `rayon`, `tracing`, `tokio-tungstenite`, etc. In a real project, these would be listed as dependencies in the `Cargo.toml` file. For standalone snippets, required crates are usually mentioned in comments. You would typically use `cargo add <crate_name>` to add them to a project.