# Dr_Quine

> A 42 school project exploring self-reproducing programs and Kleene's recursion theorem.

A **quine** is a program whose output is identical to its own source code. This project implements three programs with different self-reproduction properties, each in both **C** and **x86-64 Assembly (NASM)**.

---

## Structure

```
Dr_Quine/
├── C/
│   ├── Makefile
│   ├── Colleen.c
│   ├── Grace.c
│   └── Sully.c
└── ASM/
    ├── Makefile
    ├── Colleen.s
    ├── Grace.s
    └── Sully.s
```

---

## Programs

### Colleen — Classic Quine

When executed, prints its own source code to stdout.

```bash
./Colleen > tmp ; diff tmp Colleen.c   # no output = success
```

**C constraints:** `main` function, two comments (one inside `main`, one outside), one additional function.  
**ASM constraints:** entry point, two comments (one in/near entry point, one outside), one additional routine.

---

### Grace — Write Reproducer

When executed, writes its own source code to `Grace_kid.c` (C) or `Grace_kid.s` (ASM).

```bash
./Grace ; diff Grace.c Grace_kid.c   # no output = success
```

**C constraints:** no functions declared at all (no `main`), exactly 3 `#define`, one comment. Program runs via a macro call.  
**ASM constraints:** no extra routines beyond the entry point, exactly 3 macros, one comment.

---

### Sully — Recursive Decrement

When executed, writes its own source code to `Sully_X.c` / `Sully_X.s` where X is an integer embedded in the source (starts at 5, decremented each generation). It then compiles and runs the new file. Execution stops when X < 0.

```bash
./Sully   # spawns Sully_4, which spawns Sully_3 ... down to Sully_0, then stops
```

**Constraints:** integer X must be present in source and decremented on each generation. No other structural constraints.

---

## Build

Each folder has its own `Makefile` with the standard rules (`all`, `clean`, `fclean`, `re`).

```bash
# C
cd C && make

# ASM
cd ASM && make
```

Assembly compilation uses NASM:

```bash
nasm -f elf64 Colleen.s -o Colleen.o && gcc Colleen.o -o Colleen
```

---

## Rules

- Reading the source file at runtime is **cheating**.
- Using `argv`/`argc` is **cheating**.
- Programs must not crash (no segfault, bus error, double free, etc.).
- Both C and ASM implementations are **mandatory** for validation.
