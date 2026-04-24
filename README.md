# rslogo

A Logo programming language interpreter written in Rust. Parses Logo source files and renders turtle graphics output as SVG or PNG images.

Originally developed as a solution to COMP6991 Assignment 1 (2023 T3).

## Features

### Turtle Movement
- `FORWARD`, `BACK`, `LEFT`, `RIGHT` — move the turtle in relative directions
- `SETX`, `SETY` — set absolute position
- `SETHEADING` — set absolute heading
- `TURN` — rotate relative to current heading

### Pen Control
- `PENUP`, `PENDOWN` — toggle drawing on/off
- `SETPENCOLOR` — set pen color (16-color palette)

### Variables & Queries
- `MAKE` — assign a variable (`MAKE "x 10`)
- `ADDASSIGN` — add to an existing variable
- Variable references with `:varname` syntax
- Queries: `XCOR`, `YCOR`, `COLOR`, `HEADING`

### Control Flow
- `IF` / `WHILE` with comparison operators (`EQ`, `NE`, `GT`, `LT`)
- Logical operators: `AND`, `OR`

### Arithmetic
- Infix operators: `+`, `-`, `*`, `/`

### Procedures
- `TO ... END` — define reusable procedures with parameters

### Other
- `//` single-line comments

## Building

```bash
cargo build --release
```

## Usage

```bash
./target/release/rslogo <input.lg> <output_image> <height> <width>
```

**Arguments:**
| Argument | Description |
|----------|-------------|
| `input.lg` | Path to a Logo source file |
| `output_image` | Output path (`.svg` or `.png`) |
| `height` | Image height in pixels |
| `width` | Image width in pixels |

**Example:**
```bash
./target/release/rslogo logo_examples/3_05_box_var.lg output.svg 500 500
```

The turtle starts at the center of the canvas, heading north (0 degrees), pen up, with color index 7 (white).

## Project Structure

```
src/
├── main.rs               # Entry point, CLI argument parsing, image output
├── parser.rs              # Command dispatcher (module root)
└── parser/
    ├── turtle.rs          # Turtle state management
    ├── constant.rs        # Command keyword constants and data types
    ├── helper.rs          # Parsing utilities
    ├── function.rs        # Procedure definitions (TO...END)
    └── compute.rs         # Arithmetic expression evaluation
logo_examples/             # 47 example Logo programs
```

## Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| [clap](https://crates.io/crates/clap) | 4.4.4 | CLI argument parsing (derive mode) |
| [unsvg](https://crates.io/crates/unsvg) | 1.1.1 | SVG/PNG rendering and line drawing |

## Examples

The `logo_examples/` directory contains 47 example programs covering:

- Basic pen and movement commands
- Variable manipulation
- Conditional logic (`IF`)
- Loops (`WHILE`) and spirals
- User-defined procedures (stars, pentagrams, recursive patterns)
- Error-handling edge cases

## License

See repository for license details.
