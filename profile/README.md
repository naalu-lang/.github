<p align="center">
  <img src="https://raw.githubusercontent.com/naalu-lang/.github/main/profile/naalu-hero.svg" alt="Naalu programming language: unit-safe calculation, compiled to native code. Animated .Na logo and a formula passing the unit check." width="100%">
</p>

<h1 align="center">Naalu: a unit-safe programming language for engineering and scientific calculation</h1>

<p align="center">
  As simple as a spreadsheet formula. Checked for physical units at compile time. Compiled to native code.
</p>

Naalu is an open-source programming language for engineering calculations and scientific computing. You write named formulas with units such as `kPa`, `m` and `deg`. The compiler checks every unit before the program runs, then produces fast native code. It is a general-purpose engine for calculation in any field of science and engineering, for work done today in Excel, Mathcad and Python scripts.

```
bearing(c: kPa, phi: deg, gamma: kN/m3, B: m, Df: m) -> kPa =
  Nq = exp(pi * tan(phi)) * tan(45deg + phi/2)^2
  Nc = if(phi > 0deg, (Nq - 1) * cot(phi), 5.14)
  Ng = 2 * (Nq + 1) * tan(phi)
  c*Nc + gamma*Df*Nq + 0.5*gamma*B*Ng

test bearing(10kPa, 30deg, 18kN/m3, 2m, 1m) ≈ 1036kPa ± 1%
```

Source files end in `.na`.

## Why Naalu

- **Unit checking at compile time.** Every input and result carries a physical unit. Adding a pressure to a unit weight is a compile error with a hint, not a wrong number in a report.
- **Readable formulas.** A program is a list of named formulas with no classes, hidden state or side effects, so a checking engineer can review it top to bottom.
- **Built-in tests.** A `test` line compares a formula with a known value and runs on every build.
- **Native speed.** Units are checked and then removed, so the compiled code is plain floating-point arithmetic.
- **Easy for people and AI to write.** The whole language is small enough to read in one sitting, and error messages explain what is wrong in engineering terms.

## Design rules

- **Easy first.** A feature goes in only if it makes programs shorter or safer. No classes, no mutation, one way to do each thing.
- **Small.** The whole language fits in a few pages.
- **Fast.** Every change is tested against hand-written C.
- **An engine, not a library.** The project builds the compiler and core language. Packages for each field are for the community to write.

## Speed compared with Python and C

In three engineering benchmarks (a 2,000,000-case formula run, a nested search with iteration, and a triple-nested numerical integration), the Naalu prototype matched hand-written C and ran 12 to 36 times faster than plain Python, with identical results.

## Project status

Naalu is an early prototype (v0.2). The compiler is a single Python file that produces C. It is not ready for production work: the language has no arrays, records or modules yet, and there is no installer. The compiler source is not published yet; it will be released under the Apache 2.0 licence.

## Roadmap

1. **Foundation.** A written language specification and a public compiler repository with automatic tests.
2. **Engine core.** A compiler written in Rust that installs as one program: `naalu check`, `run`, `build` and `test`.
3. **Language for package authors.** Records, arrays with units, imports, functions as inputs, and user-defined units.
4. **Own back end.** Native code with no C compiler needed, plus automatic use of all processor cores.
5. **Packages.** A package manager, a registry and a small core library, so anyone can publish packages for their own field.
6. **Reach.** A browser playground, editor support and a bridge to Python.

## About the name

Naalu is named after Nalu, a much-loved dog.
