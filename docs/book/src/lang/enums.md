# Enums, Option, and Result

An enum is a type with a fixed set of variants, each optionally carrying a
payload.

## Declaring an enum

```kflat
enum Shape {
    Circle(int32)
    Square(int32)
    Empty
}
```

`Circle` and `Square` carry an `int32` payload; `Empty` carries nothing.

A generic enum takes type parameters:

```kflat
enum Res<T> {
    Ok(T)
    Bad
}
```

The type argument cannot be written on the variant — `Res.Bad<uint8>` does
not parse. A payload supplies it; a variant without one needs the binding
annotated:

```kflat
val a = Res.Ok(7)                  // Res<int32>, from the payload
val b: Res<uint8> = Res.Bad        // no payload to infer from
```

A constructor with the wrong number of arguments or the wrong payload type is
rejected at compile time.

## Listing the variants

`E.entries` is every variant of an enum whose variants carry nothing, in the
order they are declared. It is a list literal, so it is a `List<E>`, or an
`E[]` where an array is wanted:

```kflat
enum Light { RED, AMBER, GREEN }

fun main(): int32 {
    val all = Light.entries                 // [Light.RED, Light.AMBER, Light.GREEN]
    val fixed: Light[] = Light.entries
    return all.size() as int32 + fixed.size() as int32     // 6
}
```

An enum whose variants carry payloads has no list of values to give, and says
which variant stops it:

```console
$ komp check .
src/main.kf:8:15: error: `Shape.entries` lists a fieldless enum's variants, but `Circle` carries a payload
```

A variant named `entries` keeps its name: `E.entries` is then that variant.

## Recursive enums

A payload is stored inside the enum, so an enum cannot carry itself directly:
it would have no size. Put the recursive payload behind a pointer, such as a
`Box`:

```kflat
enum Expr {
    Num(int32)
    Add(Box<Expr>, Box<Expr>)
}

fun eval(e: &Expr): int32 {
    return when (e) {
        Num(n) => n
        Add(a, b) => eval(a) + eval(b)
    }
}

fun main(): int32 {
    val e = Expr.Add(Box.new(Expr.Num(40)), Box.new(Expr.Num(2)))
    return eval(&e)   // 42
}
```

Written `Add(Expr, Expr)`, the enum is rejected where it is declared:

```console
$ komp check .
src/main.kf:1:6: error: `Expr` holds itself by value, so it has no size; put a payload behind a pointer, such as `Box<Expr>`
```

The same holds for a struct, and for a cycle through other types: a field of
type `A?`, `A[2]`, or another struct holding an `A`, inside `A`. A `List<A>`
or `Box<A>` field is fine, since the elements live behind a pointer.

## Option and Result are ordinary enums

`Option<T>` and `Result<T, E>` are not built-in types. They are defined in
`core` as enums:

```kflat
// (simplified from libs/core/src/option.kf)
enum Option<T> {
    Some(T)
    None
}

enum Result<T, E> {
    Ok(T)
    Err(E)
}
```

Because they are ordinary enums, they work with `when`, `for`, and generic
code the same way a user-defined enum does. No special syntax is required.

To construct a value:

```kflat
val found: Option<int32> = Option.Some(42)
val missing: Option<int32> = Option.None
```

When a `when` destructures an `Option`, the compiler checks exhaustiveness:
both `Some` and `None` must be handled:

```kflat
when (opt) {
    Some(value) => { use(value) }
    None => { default }        // required: otherwise not exhaustive
}
```

## The T? sugar

`T?` is syntactic sugar for `Option<T>`. A function returning a nullable can
write the short form:

```kflat
fun find(n: int32): int32? {    // same as Option<int32>
    if n > 0 {
        return Option.Some(n)
    }
    return Option.None
}
```

Only `Option<T>` gets the `T?` shorthand. `Result<T, E>` does not.

`null` is `Option.None` wherever an optional is expected. Comparing an optional
with it tests which variant it holds, so `x == null` and `x != null` work for
any payload, whether or not it implements `Equal`. `null == x` means the same
as `x == null`:

```kflat
struct Message {
    val id: String?
}

fun has_id(m: &Message): bool {
    return m.id != null
}
```

## The ?: (elvis) operator

`?:` unwraps an `Option`, or bails or falls back to a default.
`val v = opt ?: <bail>` binds the payload when `opt` is `Some`, and runs the
right-hand side when it is `None`, after which `v` does not exist, so a bail
**must diverge**:

```kflat
fun lookup(key: str): int32? {
    if key == "a" { return Option.Some(1) }
    return Option.None
}

fun resolve(key: str): int32 {
    val v = lookup(key) ?: return -1
    return v                            // v is a plain int32 here
}
```

`return`, `break` and `continue` are all accepted, alone or ending a braced
block. A plain value is a default instead: `val v = lookup(key) ?: 0` is the
payload, or `0` when there is none. A braced block that does not diverge is
neither:

```console
$ komp check .
src/main.kf:7:5: error: a braced `?:` right-hand side is a BAIL, so it must diverge (end it with `return`, `break` or `continue`) — after it the binding does not exist. To supply a default value instead, drop the braces: `?: <value>`
```

The payoff is that the binding is not optional afterwards: `v` is an `int32`,
not an `int32?`, with no unwrap and no `when`.

A bail needs that binding, so it is written only as a `val`'s initializer.
Inside a larger expression it is refused:

```console
$ komp check .
src/main.kf:2:16: error: a `?:` that bails is only a `val`'s initializer: bind it on its own line, `val v = opt ?: return ...`, then use `v`
```

A fallback that is itself optional makes the result optional, so fallbacks
chain, and a last plain one makes the whole plain again:

```kflat
fun first(a: int32?, b: int32?): int32? {
    return a ?: b                       // int32?
}

fun pick(a: int32?, b: int32?): int32 {
    return a ?: b ?: 0                  // int32
}
```

`?:` takes an optional and nothing else. A `Result` carries the reason it
failed, and `?:` would drop it without a word, so it is refused. `.ok()` makes
the drop visible: it turns the `Result` into an optional, which `?:` takes.

```kflat
fun parse_port(text: str): Result<int32, String> {
    if text == "8080" { return Result.Ok(8080) }
    return Result.Err("not a port: ${text}")
}

fun port_or_zero(text: str): int32 {
    val port = parse_port(text).ok() ?: return 0
    return port
}
```

Without `.ok()`:

```console
$ komp check .
src/main.kf:7:16: error: `Result<int32, String>` is not an optional (`T?`): it has no `Some` or `None`, and `?:` cannot take it — `.ok()` turns it into one
```

To keep the reason, match the `Result` with `when`.

## The ?. (safe call) operator

`?.` reads a field or calls a method through an `Option`, and answers an
`Option` either way. On `None` it does not touch the receiver:

```kflat
struct P { pub var n: int32 }

fun find(k: int32): P? {
    if k == 1 { return Option.Some(P { n: 7 }) }
    return Option.None
}

fun main(): int32 {
    val a = find(1)?.n          // Option.Some(7)
    val b = find(2)?.n          // Option.None — `.n` never runs
    when (a) {
        Some(v) => println("a = ${v}")
        None    => println("a is none")
    }
    when (b) {
        Some(v) => println("b = ${v}")
        None    => println("b is none")
    }
    return 0
}
```

```console
a = 7
b is none
```

Unlike `?:`, the result stays optional — this is the operator for carrying
absence forward, where `?:` is the one for leaving it behind.

## The !! (unwrap) operator

`!!` takes the payload and aborts if there is none; on a `Result` it takes the
success payload and aborts on an `Err`. It is the escape hatch for
when you know better than the type does, and it says so at the call site:

```kflat
val a = find(1)!!           // 7
val b = find(2)!!           // aborts
```

```console
$ komp run .
src/main.kf:10:13: panic[unwrap_none]: unwrap on a None
$ echo $?
1
```

The payload moves out, so the option is spent. One that is used again
afterwards is copied, with a warning, which needs `Clone`.

The message names the operation, not the file — so prefer `?:`,
`unwrap_or` or a `when` wherever the `None` is a case you can answer.

