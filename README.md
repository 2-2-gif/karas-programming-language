# Karas Programming Language

**Karas** is a custom programming language designed as a clean alternative to Python, featuring built-in mathematical and number-theory utilities (`mathutils`), indentation-based blocks (`def` / `function`, `if` / `else`, `while`), real-time `tkinter` graph rendering (`grf(...)`), rotational pathing (`Scelastapa(x, y)`), and a static package ecosystem (**KLUOL** — *Karas Language Upload of Libraries*).

---

## Table of Contents

1. [Getting Started](#getting-started)
   - [Installation](#installation)
   - [Running `.kg` Files and the REPL](#running-kg-files-and-the-repl)
   - [Your First Karas Script](#your-first-karas-script)
2. [Language Syntax & Interpreter Behavior](#language-syntax--interpreter-behavior)
   - [Variables & Expressions](#variables--expressions)
   - [Functions (`def` and `function`)](#functions-def-and-function)
   - [Conditionals and Loops (`if` / `else`, `while`)](#conditionals-and-loops-if--else-while)
   - [Built-in Math & `mathutils` Functions](#built-in-math--mathutils-functions)
3. [Graphics & Rotational Pathing (`grf` & `Scelastapa`)](#graphics--rotational-pathing-grf--scelastapa)
   - [`grf(expr)`](#grfexpr)
   - [`Scelastapa(x, y)`](#scelastapax-y)
4. [Package Management (`karas install` & KLUOL)](#package-management-karas-install--kluol)
   - [Registry Status](#registry-status)
   - [How `.kg` Packages & `pkgs/` Work](#how-kg-packages--pkgs-work)
   - [Installing Packages](#installing-packages)
   - [Publishing a Package](#publishing-a-package)
---

## Getting Started

### Installation

Install **Karas** using `pip`:

```bash
pip install karaslang
cat << 'EOF' > "$PREFIX/bin/karas"
#!/data/data/com.termux/files/usr/bin/python
import sys
from pathlib import Path

interpreter_path = Path("/data/data/com.termux/files/usr/lib/python3.13/site-packages/interpreter.py")
if not interpreter_path.exists():
    interpreter_path = Path("/data/data/com.termux/files/home/interpreter.py")

sys.path.insert(0, str(interpreter_path.parent))

import interpreter as karas_interp

interp = karas_interp.KarasInterpreter()

args = sys.argv[1:]
if not args:
    karas_interp.repl(interp)
elif args[0] == "run" and len(args) > 1:
    interp.run_file(args[1])
elif args[0].endswith(".kg"):
    interp.run_file(args[0])
else:
    print("Usage: karas | karas run <file.kg> | karas <file.kg>")
EOF
chmod +x "$PREFIX/bin/karas"

```

### Running `.kg` Files and the REPL

Karas uses `.kg` as its standard script and module file extension and supports both file execution and an interactive REPL:

```bash
# Run a Karas program file
karas run {name}.kg
```

Inside the REPL, type `exit` to quit.

### Your First Karas Script

Create a file named `hello.kg`:

```karas
# Basic variables, mathutils, and output
n = 10
print(gauss_sum(n))
print(fibonacci(8))
```

Run it with:

```bash
karas run hello.kg
```

---

## Language Syntax & Interpreter Behavior

### Variables & Expressions

Assign values directly using `=`:

```karas
radius = 5
area = pi * radius ** 2
print(area)
```

In expressions, a digit or `)` immediately followed by `x` is normalized to multiply by `x` (for example, `2x` is evaluated as `2*x`). A `time` variable is also updated automatically with elapsed runtime in seconds.

### Functions (`def` and `function`)

Functions can be declared using either `def` or `function` with indentation-delimited bodies and `return`:

```karas
def add_ten(val):
    return val + 10

function double_it(val):
    res = val * 2
    return res

print(add_ten(5))
print(double_it(7))
```

### Conditionals and Loops (`if` / `else`, `while`)

Use indentation to define `if` / `else` branches and `while` loops:

```karas
count = 3
while count > 0:
    print(count)
    count = count - 1

if count == 0:
    print("done")
else:
    print("remaining")
```

### Built-in Math & `mathutils` Functions

The interpreter exposes standard `math` functions (`sin`, `cos`, `pi`, `exp`, `floor`, etc.), `abs`, `min`, `max`, `list`, and `mathutils` helpers:

- **Sequences & Ranges:** `gauss_sum(a)`, `counter(a, b)`, `countdown(a, b)`, `fibonacci(n)`
- **Primes & Factors:** `isprime(a)`, `isprime_bool(a)`, `primes_up_to(n)`, `primes_between(a, b)`, `nth_prime(n)`, `prime_factors(n)`, `divisors(n)`, `gcd(a, b)`, `scd(a, b)`
- **Parity, Palindromes & Digits:** `is_even(a)`, `is_odd(a)`, `factorial(x)`, `is_palindrome_num(n)`, `convert_to_palindrome(n, max_iter=1000)`, `digital_root(n)`, `is_armstrong(n)`, `g(x)`

---

## Graphics & Rotational Pathing (`grf` & `Scelastapa`)

When a script includes `grf(...)` or `Scelastapa(x, y)`, the interpreter opens a `tkinter` canvas window (`800x500`) and animates frames continuously.

### `grf(expr)`

Plots an expression evaluated across `x` in real time:

```karas
grf(sin(x))
```

### `Scelastapa(x, y)`

Renders an orbiting point around the evaluated `(x, y)` anchor using `time`:

```karas
Scelastapa(0, 0)
```

---

## Package Management (`karas install` & KLUOL)

Karas packages are distributed via **KLUOL** (*Karas Language Upload of Libraries*), hosted on GitHub Pages at:

- **Registry URL:** `https://2-2-gif.github.io/kluol-this-is-Not-all-of-name/`
- **Index File:** `https://2-2-gif.github.io/kluol-this-is-Not-all-of-name/index.json`

### Registry Status

> **Note:** No packages have been published to KLUOL yet. The registry index starts empty, and the `karas install` workflow is ready for initial `.kg` libraries.

### How `.kg` Packages & `pkgs/` Work

- Packages are `.kg` files stored in the `pkgs/` directory.
- `index.json` maps package names to their `.kg` file paths and SHA-256 checksums.
- Downloaded packages are verified against their SHA-256 hash and stored in `pkgs/<package_name>.kg`.

### Installing Packages

Install a package from the registry into `pkgs/`:

```bash
karas install <package_name>
```

Common flags:

- `--force` — Overwrite an existing file in `pkgs/`.
- `--pkgs-dir <path>` — Target a custom local directory instead of `pkgs/`.

### Publishing a Package

1. Create a `.kg` library file.
2. Place it inside `pkgs/` in the KLUOL registry repository.
3. Push to GitHub so `watch_pkgs.py` updates `index.json` and GitHub Pages serves the updated files.

---

The Karas programming language uses an interpreter.
