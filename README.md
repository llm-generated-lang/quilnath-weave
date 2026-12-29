# quilnath-weave — a self-hosting compiler for Quilnath

`weave.zorve` is written in Quilnath itself. It reads a Quilnath program
and emits a self-contained Python program that behaves the same.

```sh
quilnath run subprojects/quilnath-weave/weave.zorve INPUT.zorve OUTPUT.py
python3 OUTPUT.py [args...]
```

Debug modes (print tokens / AST, one declaration per line):

```sh
quilnath run subprojects/quilnath-weave/weave.zorve --tokens INPUT.zorve
quilnath run subprojects/quilnath-weave/weave.zorve --ast INPUT.zorve
```

## What it accepts (the subset)

- Top-level `def name(params) = expr` and `let name = expr`, possibly
  spanning several lines (a declaration ends when delimiter depth returns
  to zero and the next line starts a new `def` / `let` at column zero).
- Expressions: integer / float / string / boolean literals, `()`, lists,
  tuples, records, `let ... in ...`, `fn(params) => expr`, function
  calls, indexing, field access, unary `-` / `!`, and the binary
  operators `+ - * / % ** < <= > >= == != & |` with the reference
  precedence.
- The builtins listed in the generated prelude (arithmetic, math,
  lists, strings, `pick` / `select`, combinators `map` / `filter` /
  `fold` / `foldr` / `scan` / `iterate` / `trace`, I/O results,
  `runCommand`, `exitWith`). The terminal builtins (`term*`) are not
  emitted: weave targets batch programs.

## What it does not do

- No name resolution or type checking beyond syntax (an undefined name
  becomes a Python `NameError` at run time).
- No optimization; the generated code is a direct translation with a
  small runtime prelude.
- It does not accept the forbidden constructs — its own tokenizer and
  parser reject `if`, `while`, `&&`, `? :`, and friends, just as the
  reference does.

## How it works

- Tokenizer: a `fold` over the source characters with a mode state.
- Parser: a shunting-yard fold over tokens with an explicit operator
  stack (markers for parentheses, lists, records, calls, `let`, `fn`).
  No recursion anywhere — code generation is also a work-stack fold.
- `pick` is eager in Quilnath, so every handler that might index into
  an empty list uses total helpers (`drop_last`, `top_entry`) or defers
  through a thunk: `pick(cond, fn() => a(), fn() => b())()`.

## Self-hosting

`weave.zorve` is itself written in the subset, so:

```sh
quilnath run weave.zorve weave.zorve weave2.py   # stage 2
python3 weave2.py examples/fizzbuzz.zorve fb.py  # stage 2 compiles
python3 fb.py                                    # identical output
```

The stage-2 compiler is not byte-identical to the stage-1 source (it is
Python), but it is equivalent: it compiles the same programs to the same
behaviour. The test `test_weave_self_hosting_fixed_point` verifies this
when run with `QUILNATH_SLOW_TESTS=1` (it takes a few minutes, because
the reference interpreter is a tree-walker).
