# Karas Programming Language (`v1.2.4`)

**Karas** is a lightweight, minimalist, and autonomous programming language (`.kg` files) designed as a direct, practical alternative to Python—built strictly on the Python standard library without corporate overhead or unnecessary bloat. It features built-in mathematical and number-theory utilities (`mathutils`), brace/indentation-delimited blocks (`def` / `function`, `if` / `else`, `while`, `for`), `random` integration, file system helpers, real-time `tkinter` graph rendering (`grf(...)`), rotational pathing (`Scelastapa(x, y)`), and a sovereign package ecosystem (**KLUOL** — *Karas Language Upload of Libraries*).

---

## Table of Contents

1. [Getting Started](#getting-started)
   * [Installation](#installation)
   * [Running `.kg` Files and the REPL](#running-kg-files-and-the-repl)
   * [Your First Karas Script](#your-first-karas-script)
2. [Language Syntax & Interpreter Behavior](#language-syntax--interpreter-behavior)
   * [Variables & Expressions](#variables--expressions)
   * [Functions (`def` and `function`)](#functions-def-and-function)
   * [Conditionals and Loops (`if` / `else`, `while`, `for`)](#conditionals-and-loops-if--else-while-for)
   * [File System Utilities](#file-system-utilities)
   * [Randomness (`random`)](#randomness-random)
   * [Built-in Math & `mathutils` Functions](#built-in-math--mathutils-functions)
3. [Graphics & Rotational Pathing (`grf` & `Scelastapa`)](#graphics--rotational-pathing-grf--scelastapa)
   * [`grf(expr)`](#grfexpr)
   * [`Scelastapa(x, y)`](#scelastapax-y)
4. [Package Management (`karas install` & KLUOL)](#package-management-karas-install--kluol)
   * [Registry Status](#registry-status)
   * [How `.kg` Packages & `pkgs/` Work](#how-kg-packages--pkgs-work)
   * [Installing Packages](#installing-packages)
   * [Publishing a Package](#publishing-a-package)
5. [Changelog (`1.0.0` → `1.2.4`)](#changelog-100--124)
6. [Releases & Downloads](#releases--downloads)

---

## Getting Started

### Installation

Install **Karas** using `pip` and set up the `karas` command wrapper in Termux:

```bash
python -m pip install /path/to/karaslang-x.x.x-py3-none-any.whl
cat << 'EOF' > "$PREFIX/bin/karas"
#!/data/data/com.termux/files/usr/bin/python
import sys
from pathlib import Path

args = sys.argv[1:]

if args and args[0] in {"index", "install"}:
    candidate_dirs = [
        Path.cwd(),
        Path("/data/data/com.termux/files/home/kluol-this-is-Not-all-of-name"),
        Path("/data/data/com.termux/files/home/kluol"),
        Path("/data/data/com.termux/files/usr/lib/python3.13/site-packages"),
    ]
    for d in candidate_dirs:
        if (d / "cli.py").exists():
            sys.path.insert(0, str(d))
            break
    import cli as kluol_cli
    kluol_cli.main()
    sys.exit(0)

interpreter_path = Path("/data/data/com.termux/files/usr/lib/python3.13/site-packages/interpreter.py")
if not interpreter_path.exists():
    interpreter_path = Path("/data/data/com.termux/files/home/interpreter.py")

sys.path.insert(0, str(interpreter_path.parent))
import interpreter as karas_interp

interp = karas_interp.Karas()

if not args:
    karas_interp.repl(interp)
elif args[0] == "run" and len(args) > 1:
    interp.run_file(args[1])
elif args[0].endswith(".kg"):
    interp.run_file(args[0])
else:
    print("Usage: karas | karas run <file.kg> | karas <file.kg> | karas index ... | karas install ...")
EOF
chmod +x "$PREFIX/bin/karas"
```

### Running `.kg` Files and the REPL

Karas uses `.kg` as its standard script and module file extension and supports both file execution and an interactive REPL:

```bash
# Start interactive REPL
karas

# Run a Karas program file
karas run {name}.kg
```
or
```bash
karas {name}.kg
```

Inside the REPL, type `exit` to quit.

### Your First Karas Script

Create a file named `hello.kg`:

```text
# Basic variables, mathutils, and output
n = 10
print(gauss_sum(n))
print(fibonacci(8))
print()
```

Run it with:

```bash
karas run hello.kg
```
or
```bash
karas hello.kg
```

---

## Language Syntax & Interpreter Behavior

### Variables & Expressions

Assign values directly using `=`:

```text
radius = 5
area = pi * radius ** 2
print(area)
```

In expressions, a digit or `)` immediately followed by `x` is normalized to multiply by `x` (for example, `2x` is evaluated as `2*x`). A `time` variable is also updated automatically with elapsed runtime in seconds. Empty `print()` calls are supported cleanly alongside evaluated expressions.

### Functions (`def` and `function`)

Functions can be declared using either `def` or `function` with brace-delimited bodies and `return`:

```text
def add_ten(val) {
    return val + 10
}
function double_it(val) {
    res = val * 2
    return res
}
print(add_ten(5))
print(double_it(7))
```

### Conditionals and Loops (`if` / `else`, `while`, `for`)

Use `{}` blocks to define `if` / `else` branches, `while` loops, and `for ... in ...` loops:

```text
count = 3
while count > 0 {
    print(count)
    count = count - 1
}
if count == 0 {
    print("done")
}
else {
    print("remaining")
}
for item in range(3) {
    print(item)
}
```

### File System Utilities

Built-in file helpers allow reading, writing, appending, and checking files directly in `.kg` scripts:

* `read_file(path)`
* `write_file(path, text)`
* `append_file(path, text)`
* `file_exists(path)`

### Randomness (`random`)

Public functions from Python's `random` module are exposed directly in the interpreter environment alongside `random`.

### Built-in Math & `mathutils` Functions

The interpreter exposes standard `math` functions (`sin`, `cos`, `pi`, `exp`, `floor`, `gcd`, etc.), built-ins (`abs`, `min`, `max`, `list`, `len`, `range`, `round`, `str`, `int`, `float`), and `mathutils` helpers:

* **Sequences & Ranges:** `gauss_sum(a)`, `counter(a, b)`, `countdown(a, b)`, `fibonacci(n)`
* **Primes & Factors:** `isprime(a)` (renamed from `isprime_bool`; `isprime` and `gcd` are removed from `mathutils` while `gcd` remains available via `math`), `primes_up_to(n)`, `primes_between(a, b)`, `nth_prime(n)`, `prime_factors(n)`, `divisors(n)`, `scd(a, b)`
* **Calculus & Point Counting:** `integrate_trap(fn, a, b, n=1000)`, `f2(t, x)`, `factorial(x)`, `g(x)` (computes the number of points needed to draw `x` using the `0`–`10` lookup table and recursion for values greater than `10` or negative values)
* **Parity, Palindromes & Digits:** `is_even(a)`, `is_odd(a)`, `is_palindrome_num(n)`, `convert_to_palindrome(n, max_iter=1000)`, `digital_root(n)`, `is_armstrong(n)`

---

## Graphics & Rotational Pathing (`grf` & `Scelastapa`)

When a script includes `grf(...)` or `Scelastapa(x, y)`, the interpreter opens a `tkinter` canvas window (`800x500`) and animates frames continuously.

### `grf(expr)`

Plots an expression evaluated across `x` in real time:

```text
grf(sin(2x))
```

### `Scelastapa(x, y)`

Renders an orbiting point around the evaluated `(x, y)` anchor using `time`:

```text
Scelastapa(0, 0)
```

---

## Package Management (`karas install` & KLUOL)

Karas packages are distributed via **KLUOL** (*Karas Language Upload of Libraries*), the official self-governed registry for Karas:

* **Registry URL:** `https://2-2-gif.github.io/kluol-this-is-Not-all-of-name/`
* **Index File:** `https://2-2-gif.github.io/kluol-this-is-Not-all-of-name/index.json`

### Registry Status

> **Note:** KLUOL starts empty and serves as the official index and verification layer for `.kg` libraries. The web interface (`index.html`) is strictly read-only (registry viewer and local `.kg` generator) with zero browser tokens or direct write requests.

### How `.kg` Packages & `pkgs/` Work

* Packages are `.kg` files stored in `pkgs/` with local archive history in `pkgs/.archive/`.
* `index.json` and `manifest.json` track package metadata and `SHA-512` integrity digests.
* Downloaded packages are verified against their `SHA-512` digest before installation into `~/.karas/pkgs/`.

### Installing Packages

Install a package from the registry:

```bash
karas install <package_name>
```

Common flags:

* `--version <ver>` — Install a specific version from history.
* `--sha512 <digest>` — Require an exact `SHA-512` digest.
* `--list-history` — Print available history entries and exit.
* `--root <path>` — Target a custom installation root.

### Publishing a Package

KLUOL uses a **dual-track, zero-browser-token publishing model** so `sync_pkgs.yml` remains the immutable gatekeeper without exposing secrets in `index.html` or storing long-lived PATs on devices:

1. **Official Maintainer Track (GitHub App / Termux or Direct Edit):**
   * Create a `.kg` library file.
   * Publish via a **GitHub App** script in Termux (signing a short-lived JWT to mint hourly installation tokens—or using `git push` / GitHub editor on `pkgs/<name>.kg`), keeping `App ID`, `Installation ID`, and the `.pem` key outside the repository.
   * `sync_pkgs.yml` validates the package, computes `SHA-512`, archives prior versions in `pkgs/.archive/`, and updates `index.json` and `manifest.json` (or run `karas index --karas-version 1.2.4` locally when rebuilding metadata).
2. **Community Contributor Track (No Maintainer Token Required):**
   * Fork the registry and submit a **Pull Request** adding `pkgs/<name>.kg` (or publish the `.kg` file on the contributor's own repository/account for maintainer review and inclusion).
   * Automated PR checks verify formatting and `SHA-512` integrity before merging into `main`, where `sync_pkgs.yml` seals the official registry entry.

---

## Changelog (`1.0.0` → `1.2.4`)

* **`v1.2.4`:** Updated README metadata to `v1.2.4` and documented the dual-track KLUOL publishing flow (GitHub App short-lived tokens for maintainers and Fork/PR verification for contributors, keeping `index.html` read-only).
* **`v1.2.0`:** Aligned CLI (`karas`) with KLUOL `v1.2.0` (`--version`, `--sha512`, `--list-history`, `--max-history`), linked official GitHub Releases in documentation, and updated README metadata.
* **`v1.1.4`:** `{}` instead of tabs for easy writing.
* **`v1.1.2`:** Refined indentation handling, supported empty `print()` calls cleanly, and trimmed interpreter size to ~`7.58 KB` (down from `8.02 KB` in `v1.0.3`).
* **`v1.1.0`:** Added `for` loops, file system helpers (`read_file`, `write_file`, `append_file`, `file_exists`), and `random` integration; updated `mathutils` by removing `isprime` and `gcd` from `mathutils` and renaming `isprime_bool` to `isprime`.

---

## Releases & Downloads

Official releases, archives, and builds for **Karas** are hosted on GitHub Releases:

* **Releases:** [Releases Link](https://github.com/2-2-gif/karas-programming-language/releases)