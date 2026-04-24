# RSLogo

A Logo language interpreter written in Rust that parses human-readable drawing commands and generates SVG or PNG images. Originally developed as a solution to COMP6991 Assignment 1 (2023 T3).

## Architecture

```mermaid
graph TD
    A[Logo Source File .lg] --> B[main.rs - CLI & File I/O]
    B --> C[parser.rs - Command Dispatcher]
    C --> D[turtle.rs - Turtle State Machine]
    C --> E[constant.rs - Command Definitions]
    C --> F[helper.rs - Parsing & Control Flow]
    C --> G[compute.rs - Expression Evaluation]
    C --> H[function.rs - Procedure Handling]
    D --> I[unsvg - SVG/PNG Rendering]
    I --> J[Output Image .svg/.png]
```

## Module Dependencies

```mermaid
graph LR
    main --> parser
    parser --> turtle
    parser --> constant
    parser --> helper
    parser --> function
    parser --> compute
    helper --> constant
    helper --> compute
    function --> turtle
    turtle --> constant
    main --> unsvg
    turtle --> unsvg
```

## Command Execution Flow

```mermaid
flowchart TD
    Start([Read .lg file]) --> Parse[Split into lines]
    Parse --> Loop{For each line}
    Loop --> Skip{Empty or comment?}
    Skip -- Yes --> Loop
    Skip -- No --> Tokenize[Split line into tokens]
    Tokenize --> Match{Match command}
    Match --> Move[FORWARD/BACK/LEFT/RIGHT]
    Match --> Pen[PENUP/PENDOWN]
    Match --> Set[SETX/SETY/SETHEADING/SETPENCOLOR]
    Match --> Var[MAKE/ADDASSIGN]
    Match --> Flow[IF/WHILE]
    Match --> Proc[TO...END / Call]
    Move --> UpdateTurtle[Update turtle state]
    Pen --> UpdateTurtle
    Set --> UpdateTurtle
    Var --> UpdateTurtle
    Flow --> EvalCond[Evaluate condition]
    EvalCond -- true --> Loop
    EvalCond -- false --> SkipBlock[Skip to closing bracket]
    SkipBlock --> Loop
    Proc --> NewTurtle[Spawn child turtle]
    NewTurtle --> Loop
    UpdateTurtle --> Draw{Pen down?}
    Draw -- Yes --> Render[Draw line via unsvg]
    Draw -- No --> CalcPos[Calculate new position]
    Render --> Loop
    CalcPos --> Loop
    Loop -- Done --> Save([Save SVG/PNG])
```

## Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (edition 2021)
- Cargo (included with Rust)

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
| `FILE_PATH` | Path to a `.lg` Logo source file |
| `IMAGE_PATH` | Output path (`.svg` or `.png`) |
| `HEIGHT` | Canvas height in pixels |
| `WIDTH` | Canvas width in pixels |

The turtle starts at the center of the canvas `(WIDTH/2, HEIGHT/2)`, facing up (heading 0), with the pen up and color index 7 (white).

### Example

```bash
cargo run -- logo_examples/3_05_spiral.lg output.svg 500 500
```

## Logo Language Reference

### Pen Control

| Command | Arguments | Description |
|---------|-----------|-------------|
| `PENUP` | none | Lift the pen (movement without drawing) |
| `PENDOWN` | none | Lower the pen (movement draws lines) |
| `SETPENCOLOR` | `<index>` | Set pen color (integer index into color palette) |

### Movement

| Command | Arguments | Description |
|---------|-----------|-------------|
| `FORWARD` | `<distance>` | Move forward by distance |
| `BACK` | `<distance>` | Move backward by distance |
| `LEFT` | `<distance>` | Move left by distance |
| `RIGHT` | `<distance>` | Move right by distance |

### Position & Heading

| Command | Arguments | Description |
|---------|-----------|-------------|
| `SETX` | `<value>` | Set absolute X coordinate |
| `SETY` | `<value>` | Set absolute Y coordinate |
| `SETHEADING` | `<degrees>` | Set absolute heading (integer) |
| `TURN` | `<degrees>` | Rotate heading by relative degrees (integer) |

### Variables

| Command | Arguments | Description |
|---------|-----------|-------------|
| `MAKE` | `"name <value>` | Create or update a variable |
| `ADDASSIGN` | `"name <value>` | Add a numeric value to an existing variable |

### Queries

| Query | Returns |
|-------|---------|
| `XCOR` | Current X coordinate |
| `YCOR` | Current Y coordinate |
| `COLOR` | Current pen color index |
| `HEADING` | Current heading in degrees |

### Control Flow

| Command | Syntax | Description |
|---------|--------|-------------|
| `IF` | `IF <cond1> <cond2> [` ... `]` | Execute block if condition is true |
| `WHILE` | `WHILE <cond1> <cond2> [` ... `]` | Repeat block while condition is true |

**Condition operators**: `EQ` (equal), `NE` (not equal), `LT` (less than), `GT` (greater than), `AND`, `OR`

### Procedures

```
TO <name> "arg1 "arg2 ...
  <commands>
END
```

Define reusable procedures with arguments. Procedures execute with their own variable scope but inherit turtle state from the caller.

### Arithmetic

Prefix operators supported in expressions: `+`, `-`, `*`, `/`

Operators precede their operands (prefix notation):

```logo
FORWARD + "5 "3       // moves forward by 8
MAKE "X * "2 "6       // sets X to 12
FORWARD + * "2 "3 "1  // nested: (2*3)+1 = 7
```

### Syntax Rules

- **Variable reference**: `:varname` (dereference a variable)
- **Literal value**: `"value` (string or numeric literal)
- **Comments**: Lines starting with `//` are ignored
- **Blank lines**: Ignored

## Code Examples

### Drawing a Shape

```logo
// Draw a simple shape
PENDOWN
FORWARD "50
LEFT "50
TURN "180
FORWARD "50
TURN "180
LEFT "-50
```

### Spiral with Variables and Loops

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

### Procedures (Star Pattern)

```logo
TO PENTAGRAM "size
  MAKE "COUNTER "0
  WHILE NE :COUNTER "5 [
    FORWARD :size
    TURN "144
    ADDASSIGN "COUNTER "1
  ]
END

PENDOWN

MAKE "C "0
WHILE NE :C "200 [
      TURN "7
      PENTAGRAM * :C "3
      ADDASSIGN "C "2
      SETPENCOLOR "1
]
```

## Project Structure

```
rslogo/
├── Cargo.toml              # Package manifest (clap 4.4.4, unsvg 1.1.1)
├── README.md
├── src/
│   ├── main.rs             # CLI argument parsing, file I/O, image output
│   ├── parser.rs           # Command dispatcher (turtle_move loop)
│   └── parser/
│       ├── turtle.rs        # Turtle state machine (position, heading, pen, vars)
│       ├── constant.rs      # Command string constants, types, utility functions
│       ├── helper.rs        # Value parsing, MAKE/ADDASSIGN, control flow handling
│       ├── function.rs      # Procedure definition and argument parsing
│       └── compute.rs       # Arithmetic expression evaluation
└── logo_examples/           # 47 example .lg files across stages 0-5
    ├── 0_*.lg               # Stage 0: Empty files and comments
    ├── 1_*.lg               # Stage 1: Basic commands (pen, movement, heading)
    ├── 2_*.lg               # Stage 2: Variables, queries, ADDASSIGN
    ├── 3_*.lg               # Stage 3: Control flow (IF, WHILE)
    ├── 4_*.lg               # Stage 4: Arithmetic and logical expressions
    └── 5_*.lg               # Stage 5: Procedures (TO/END)
```

## Implementation Stages

The project was built incrementally across 6 stages:

| Stage | Feature | Examples |
|-------|---------|----------|
| 0 | Empty files and comments | `0_00_empty_file.lg` |
| 1 | Basic turtle commands (pen, movement, heading, position) | `1_00` - `1_13` |
| 2 | Variables (`MAKE`), queries (`XCOR`/`YCOR`), `ADDASSIGN` | `2_00` - `2_06` |
| 3 | Control flow (`IF`, `WHILE`), nested conditionals | `3_00` - `3_08` |
| 4 | Arithmetic expressions, logical operators (`AND`, `OR`) | `4_00` - `4_09` |
| 5 | User-defined procedures (`TO`/`END`) | `5_00` - `5_04` |
