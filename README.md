# RSLogo

A Rust implementation of a [Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)) interpreter that parses Logo programs and renders the resulting turtle graphics as SVG or PNG images.

Originally developed as a solution to COMP6991 Assignment 1 (2023 T3).

## Architecture

```mermaid
graph TD
    A[CLI Input] -->|file_path, image_path,<br/>height, width| B[main.rs]
    B --> C[Parse File]
    C --> D[Vec of Lines]
    D --> E[parser::turtle_move]
    E --> F{Command Router}
    F -->|Movement| G[turtle.moving]
    F -->|Pen Control| H[turtle.set_pendown / set_penup]
    F -->|Variables| I[helper::make_cmd / add_assign]
    F -->|Control Flow| J[helper::check_condition]
    F -->|Procedures| K[function::define_procedure]
    G --> L[unsvg::Image]
    L --> M{Output Format}
    M -->|.svg| N[SVG File]
    M -->|.png| O[PNG File]
```

## Module Structure

```mermaid
graph LR
    main[main.rs] --> parser[parser.rs]
    parser --> turtle[turtle.rs<br/>Turtle state & movement]
    parser --> constant[constant.rs<br/>Constants & types]
    parser --> helper[helper.rs<br/>Value parsing & conditions]
    parser --> function[function.rs<br/>Procedure handling]
    parser --> compute[compute.rs<br/>Expression evaluation]
```

## Command Processing Flow

```mermaid
flowchart TD
    Start([Read line]) --> Trim[Trim whitespace]
    Trim --> Empty{Empty or<br/>comment?}
    Empty -->|Yes| Skip[Skip line]
    Empty -->|No| Split[Split into tokens]
    Split --> Match{Match command}
    Match -->|TO| DefProc[Define procedure]
    Match -->|FORWARD, BACK,<br/>LEFT, RIGHT| Move[Move turtle]
    Match -->|SETX, SETY| SetPos[Set position]
    Match -->|PENUP, PENDOWN| Pen[Toggle pen]
    Match -->|MAKE| Var[Set variable]
    Match -->|IF, WHILE| Cond[Evaluate condition]
    Match -->|ADDASSIGN| Add[Add to variable]
    Match -->|SETPENCOLOR| Color[Set color]
    Match -->|TURN, SETHEADING| Dir[Set direction]
    Match -->|Other| CallProc[Call procedure]
    Cond -->|True| Enter[Enter block]
    Cond -->|False| SkipBlock[Skip to close bracket]
    Skip --> Next([Next line])
    Move --> Next
    SetPos --> Next
    Pen --> Next
    Var --> Next
    Add --> Next
    Color --> Next
    Dir --> Next
    DefProc --> Next
    CallProc --> Next
    Enter --> Next
    SkipBlock --> Next
```

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (edition 2021 or later)

### Build

```bash
cargo build --release
```

### Run

```bash
cargo run -- <FILE_PATH> <IMAGE_PATH> <HEIGHT> <WIDTH>
```

| Argument | Description |
|----------|-------------|
| `FILE_PATH` | Path to a `.lg` Logo program file |
| `IMAGE_PATH` | Output path (must end in `.svg` or `.png`) |
| `HEIGHT` | Image height in pixels |
| `WIDTH` | Image width in pixels |

The turtle starts at the center of the canvas (`width/2`, `height/2`), heading north (0 degrees), with the pen up and color index 7 (white).

### Example

```bash
# Draw a colorful spiral
cargo run -- logo_examples/3_05_spiral.lg spiral.svg 500 500

# Render procedural box art as PNG
cargo run -- logo_examples/5_00_boxes.lg boxes.png 400 400
```

## Logo Language Reference

### Pen Control

| Command | Arguments | Description |
|---------|-----------|-------------|
| `PENUP` | — | Lift pen (movement won't draw) |
| `PENDOWN` | — | Lower pen (movement will draw) |
| `SETPENCOLOR` | `<index>` | Set pen color (integer 0–15) |

### Movement

| Command | Arguments | Description |
|---------|-----------|-------------|
| `FORWARD` | `<distance>` | Move forward |
| `BACK` | `<distance>` | Move backward |
| `LEFT` | `<distance>` | Move left |
| `RIGHT` | `<distance>` | Move right |
| `SETX` | `<value>` | Set absolute X position |
| `SETY` | `<value>` | Set absolute Y position |

### Direction

| Command | Arguments | Description |
|---------|-----------|-------------|
| `TURN` | `<degrees>` | Rotate relative to current heading |
| `SETHEADING` | `<degrees>` | Set absolute heading |

### Variables

| Command | Arguments | Description |
|---------|-----------|-------------|
| `MAKE` | `"name` `<value>` | Create or update a variable |
| `ADDASSIGN` | `"name` `<value>` | Add a numeric value to an existing variable |

**Variable syntax:**
- `:varname` — dereference a variable (read its value)
- `"value` — a literal value (number or string)

### Queries

Use these anywhere a value is expected to read turtle state:

| Query | Returns |
|-------|---------|
| `XCOR` | Current X position |
| `YCOR` | Current Y position |
| `COLOR` | Current color index |
| `HEADING` | Current heading in degrees |

### Arithmetic

Infix operators can be used in expressions:

```
+ - * /
```

Example: `FORWARD + :dist "10` moves forward by `dist + 10`.

### Control Flow

**IF statement:**
```
IF <cond> <val1> <val2> [
    // commands
]
```

**WHILE loop:**
```
WHILE <cond> <val1> <val2> [
    // commands
]
```

**Conditions:** `EQ` (equal), `NE` (not equal), `LT` (less than), `GT` (greater than), `AND`, `OR`

### Procedures

Define reusable procedures with `TO` / `END`:

```
TO ProcedureName :arg1 :arg2
    // commands using :arg1 and :arg2
END
```

Call them by name:

```
ProcedureName "value1 "value2
```

### Comments

Lines starting with `//` are ignored.

## Code Examples

### Basic Drawing

```logo
// Draw a line
PENDOWN
FORWARD "100
```

### Using Variables

```logo
PENDOWN
MAKE "side "60
FORWARD :side
TURN "90
FORWARD :side
TURN "90
FORWARD :side
TURN "90
FORWARD :side
```

### Spiral with Color

```logo
MAKE "LOOP "TRUE
MAKE "DIST "5
MAKE "COLOR "1

PENDOWN

WHILE EQ :LOOP "TRUE [
    SETPENCOLOR :COLOR
    FORWARD :DIST
    TURN "90
    ADDASSIGN "DIST "5
    ADDASSIGN "COLOR "1

    IF EQ XCOR "10 [
        MAKE "LOOP "FALSE
    ]
    IF EQ :COLOR "15 [
        MAKE "COLOR "1
    ]
]
```

### Procedures

```logo
TO Box
    FORWARD "10
    LEFT "10
    BACK "10
    RIGHT "10
END

PENDOWN

MAKE "BOXLINE "2
WHILE LT :BOXLINE "60 [
    TURN "20
    SETPENCOLOR + COLOR "2
    Box
    IF LT "8 COLOR [
        SETPENCOLOR "2
    ]
    ADDASSIGN "BOXLINE "2
]
```

## Project Structure

```
rslogo/
├── Cargo.toml              # Project manifest (clap 4.4.4, unsvg 1.1.1)
├── README.md
├── src/
│   ├── main.rs             # CLI entry point, file I/O, image output
│   └── parser/
│       ├── mod.rs           # Command router (turtle_move)
│       ├── turtle.rs        # Turtle state, movement, variable/function maps
│       ├── constant.rs      # Command constants, types (VarMapValue, Func, Condition)
│       ├── helper.rs        # Value parsing, MAKE, ADDASSIGN, control flow
│       ├── function.rs      # Procedure definition and argument parsing
│       └── compute.rs       # Arithmetic expression evaluation
├── src/parser.rs            # Module declarations, turtle_move entry point
└── logo_examples/           # 47 example programs (stages 0–5)
    ├── 0_*.lg               # Stage 0: empty files, comments
    ├── 1_*.lg               # Stage 1: basic commands
    ├── 2_*.lg               # Stage 2: variables and queries
    ├── 3_*.lg               # Stage 3: control flow (IF, WHILE)
    ├── 4_*.lg               # Stage 4: arithmetic and logic
    └── 5_*.lg               # Stage 5: procedures (TO/END)
```

## Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| [clap](https://crates.io/crates/clap) | 4.4.4 | Command-line argument parsing (derive) |
| [unsvg](https://crates.io/crates/unsvg) | 1.1.1 | SVG/PNG rendering and turtle line drawing |
