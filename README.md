# Ook! Interpreter for LaTeX

A LaTeX package implementing an Ook! esoteric programming language interpreter, compatible with TeXLive 2019 and later.

> **Note:** This implementation does not support loops (`Ook? Ook!` / `Ook! Ook?`) or input (`Ook. Ook!`). Programs are limited to sequential increment, decrement, move, and output operations.

## What is Ook!?

Ook! is an esoteric programming language created by David Morgan-Mar. It's functionally identical to Brainfuck but uses orangutan-inspired syntax with combinations of `Ook.`, `Ook?`, and `Ook!`.

## Files

- **ook.sty** — The main LaTeX package implementing the Ook! interpreter
- **ook-examples-simple.tex/pdf** — Basic examples (Hi, ABC, Hello, 2+3=5)
- **ook-arithmetic-demo.tex/pdf** — Comprehensive arithmetic demonstrations
- **ook-pi-simple.tex/pdf** — Simple pi output (3.14159)
- **ook-pi-calculation.tex/pdf** — Pi digit output with mathematical context (355/113, 22/7)
- **README.md** — This file

## Quick Start

```latex
\documentclass{article}
\usepackage{ook}

\begin{document}
% Output "Hi" (H=72, i=105)
\ookrun{%
  % 72 increments for 'H'
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%10
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%20
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%30
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%40
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%50
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%60
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%70
  \OokI\OokI\OokO%72, output 'H'
  % 33 more increments for 'i' (72+33=105)
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%10
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%20
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%30
  \OokI\OokI\OokI\OokO%33, output 'i'
}
\end{document}
```

See `ook-examples-simple.tex` for the full working source.

## Available Macros

| Macro | Ook! Equivalent | Description |
|-------|-----------------|-------------|
| `\OokR` | `Ook. Ook?` | Move pointer right |
| `\OokL` | `Ook? Ook.` | Move pointer left |
| `\OokI` | `Ook. Ook.` | Increment current cell (wraps 255→0) |
| `\OokD` | `Ook! Ook!` | Decrement current cell (wraps 0→255) |
| `\OokO` | `Ook! Ook.` | Output character at current cell |

Loop (`Ook? Ook!` / `Ook! Ook?`) and input (`Ook. Ook!`) operations are not implemented.

## Commands

- `\ookrun{commands}` — Execute Ook! commands and output the result inline
- `\ookverbatim{commands}` — Same as `\ookrun` but wraps the output in `\texttt{}` (typewriter font)

Both commands reset all 256 memory cells and the pointer to zero before each run.

## Examples

### 1. Simple Output

```latex
% Output ASCII 3
\ookrun{\OokI\OokI\OokI\OokO}
```

### 2. Arithmetic: 2 + 3 = 5

```latex
\ookrun{%
  \OokI\OokI              % Cell 0 = 2
  \OokR                   % Move to cell 1
  \OokI\OokI\OokI         % Cell 1 = 3
  \OokL                   % Back to cell 0
  % Transfer cell 1 into cell 0 (3 iterations)
  \OokR\OokD\OokL\OokI    % cell0=3, cell1=2
  \OokR\OokD\OokL\OokI    % cell0=4, cell1=1
  \OokR\OokD\OokL\OokI    % cell0=5, cell1=0
  % Add 48 to convert value 5 to ASCII '5' (53)
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%10
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%20
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%30
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%40
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%48
  \OokO                   % Output '5'
}
```

### 3. Pi Digits (3.14159)

Each character is built by incrementing or decrementing from the previous cell value:

```latex
\ookrun{%
  % '3' = ASCII 51
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%10
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%20
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%30
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%40
  \OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI\OokI%50
  \OokI\OokO%51, output '3'
  \OokD\OokD\OokD\OokD\OokD\OokO%46, output '.'  (51-5=46)
  \OokI\OokI\OokI\OokO%49, output '1'            (46+3=49)
  \OokI\OokI\OokI\OokO%52, output '4'            (49+3=52)
  \OokD\OokD\OokD\OokO%49, output '1'            (52-3=49)
  \OokI\OokI\OokI\OokI\OokO%53, output '5'       (49+4=53)
  \OokI\OokI\OokI\OokI\OokO%57, output '9'       (53+4=57)
}
```

## Compilation

```bash
pdflatex ook-examples-simple.tex
pdflatex ook-arithmetic-demo.tex
pdflatex ook-pi-simple.tex
pdflatex ook-pi-calculation.tex
```

## Example Documents

### ook-examples-simple.pdf
- Output "Hi"
- Output "ABC"
- Output "5"
- Arithmetic: 2 + 3 = 5
- Output "Hello"

### ook-arithmetic-demo.pdf
- 2 + 3 = 5 (detailed algorithm walkthrough)
- 1 + 1 = 2
- 4 + 3 = 7
- 5 + 4 = 9
- Full equation string: "2+3=5"

### ook-pi-simple.pdf
- Pi digit output: 3.14159

### ook-pi-calculation.pdf
- Pi digit output with mathematical context
- Rational approximations: 22/7 and 355/113
- Historical background: Archimedes, Zu Chongzhi
- Conceptual overview of the BBP formula

## Mathematical Demonstrations

### Arithmetic

Addition is performed by transferring a value between memory cells:

1. Store the first number in cell 0
2. Store the second number in cell 1
3. Repeatedly decrement cell 1 and increment cell 0 until cell 1 reaches zero
4. Add 48 (ASCII offset for `'0'`) and output

### Pi Digits

The pi documents output `3.14159` by encoding each character as an ASCII value and navigating between them using increments and decrements on a single cell. No actual division is performed at runtime — the digit sequence is hardcoded based on known approximations.

The `ook-pi-calculation.tex` document provides mathematical context for the approximations used:

1. **Zu Chongzhi's Approximation** (429–500 AD): π ≈ 355/113 = 3.14159292… (accurate to 6 decimal places, error ≈ 0.00000027)
2. **Archimedes' Approximation**: π ≈ 22/7 = 3.142857…
3. **BBP Formula** (1995): Conceptual overview only

## Features

- 256 memory cells with 8-bit values (0–255)
- Pointer and cell values wrap on overflow/underflow (255+1→0, 0-1→255)
- Character output via `\char`
- Simple macro-based interface
- Compatible with TeXLive 2019 and later
- No external dependencies

## Technical Details

The interpreter uses plain TeX counters and macros for maximum compatibility:

- 256 `\newcount` registers for memory cells (`\ookcell0` through `\ookcell255`)
- `\ookptr` counter tracks the current cell pointer
- Cell and pointer wrapping via `\ifnum` guards
- Output accumulated in `\ookoutput` using `\edef` and `\char`
- `\ookreset` clears all cells and the output buffer before each `\ookrun`

## Limitations

- **No loops**: `Ook? Ook!` (loop start) and `Ook! Ook?` (loop end) are not implemented
- **No input**: `Ook. Ook!` is not implemented
- **Sequential only**: Programs must be fully unrolled — any repetition requires explicit macro repetition
- Memory is fixed at 256 cells (the `\newcount` loop in `ook.sty` can be extended if needed)

## License

This package is provided as-is for educational and entertainment purposes.

## References

- [Ook! Language Specification](https://esolangs.org/wiki/Ook!)