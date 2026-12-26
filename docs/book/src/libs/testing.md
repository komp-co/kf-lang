# testing

`testing` is the crate tests are written against. It depends only on `core`.
A crate with tests names it in
[`[dev-dependencies]`](https://github.com/komp-co/komp/blob/main/docs/book/src/start/projects.md#dev-dependencies), so it is
compiled with the crate's `_test.kf` files and left out of a normal build:

```toml
[dev-dependencies]
testing = { path = "../libs/testing" }
```

A program that runs tests itself names it in `[dependencies]` instead.

`core` cannot depend on `testing`, which depends on it, so core's own tests
live in a crate of their own, `libs/core-tests`, and test core through its
public API.

## Running tests

`testing` declares [`@test` and `@disabled`](../lang/annotations.md#test), and
`run_tests` is the entry point of a test program: `komp test` builds the main
`return run_tests(&annotated<test>(), &annotated<disabled>())`.

```kflat
import testing.disabled
import testing.run_tests
import testing.test

@test(name = "one and one make two")
fun adds(): void { assert_eq(1 + 1, 2, "one and one") }

fun main(): int32 {
    return run_tests(&annotated<test>(), &annotated<disabled>())
}
```

Each test runs in its own child process, so a panic fails that test and the
run goes on; a disabled test is reported as ignored. The exit code is 1 when a
test failed. The program answers three flags:

| Flag | Does |
|---|---|
| `--filter <substring>` | runs the tests whose name, or shown name, contains it; fails when none does |
| `--run-test <name>` | runs one test in this process |
| `--list` | prints each test as one JSON line and runs nothing |

A `--list` line names the function, the name shown, its module, its file and
line, the fault kind it expects (`""` for none, `"any"` for any), and the
reason it is disabled, or `null`:

```json
{"name":"adds","shown":"one and one make two","module":"app","file":"src/lib_test.kf","line":4,"panics":"","disabled":null}
```

## Assertions

`core`'s `assert` and `assert_eq` are functions, so a failure can only print
the label it was given. The assertions here are
[templates](../lang/templates.md#templates-you-call): a failure also says where
it is, how it is written and what the values were.

```kflat
import testing.*

@test
fun counts_the_words(): void {
    val words = "a b c".split(" ")
    assert_eq!(words.size(), 4)
}
```

```console
src/lib_test.kf:6: assert_eq!(words.size(), 4) failed
  expected: 4
  actual: 3
```

| Assertion | Fails unless |
|---|---|
| `assert!(condition)` | it is true |
| `assert_eq!(actual, expected)` | the two are equal |
| `assert_ne!(actual, unexpected)` | they differ |
| `assert_lt!(actual, limit)`, `assert_le!`, `assert_gt!`, `assert_ge!` | `<`, `<=`, `>`, `>=` holds |
| `assert_contains!(text, part)` | the `str` holds the other |
| `assert_near!(actual, expected, tolerance)` | two `float64` are at most `tolerance` apart |

Each takes a `message: str` last, printed under the values. The values are
borrowed, and printed through `Debug`. A failure ends the test with
`Fault.AssertionFailed`.
