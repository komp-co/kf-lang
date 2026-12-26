# Structs

A struct declares named fields. Each field has a name and a type.

## Declaring a struct

```kflat
struct Point {
    var x: int32
    var y: int32
}
```

One field per line. There is no separator between fields — not a comma and not
a semicolon — so a struct cannot be written on a single line. The same is true
of enum variants.

Fields are mutable by default when the struct itself is in a `var` binding.

A field is private to its [module](modules.md), the directory its struct is
declared in. `internal` opens it to the whole crate, and `pub` to every crate
that depends on this one:

```kflat
// src/player/player.kf
pub struct Player {
    var paddle: int32
    internal var lives: int32
    pub var points: int32
}

pub fun new_player(): Player {
    return Player { paddle: 0, lives: 3, points: 0 }
}
```

`src/main.kf` is the crate's root module, so it may read `points` and
`lives`, but not `paddle`. The same goes for writing to a field and for
naming it in a struct literal:

```kflat
import game.player.new_player

fun main(): int32 {
    val player = new_player()
    println(player.points + player.lives)
    return player.paddle
}
```

```console
$ komp check .
src/main.kf:6:12: error: field `paddle` of `Player` is private to `game.player`
        return player.paddle
               ^~~~~~~~~~~~~
```

`pub` on the struct itself is not checked yet ([#53]): naming a dependency's
struct without `pub` passes `komp check` and fails when cc compiles it.

[#53]: https://github.com/komp-co/kf-lang/issues/53

A struct with no fields may leave out its braces and end at its name. Such a
struct is a handy place to group [static methods](#impl-blocks):

```kflat
struct Geometry

impl Geometry {
    static fun manhattan(x: int32, y: int32): int32 { return x + y }
}

val d = Geometry.manhattan(3, 4)
```

`struct Geometry` is the same declaration as `struct Geometry {}`, and its
value is still written `Geometry {}`. Anything but the end of the line after
the name is an error:

```text
src/main.kf:1:17: error: expected `{` or the end of the line after the struct name, found `x`
```

## Construction

A struct literal is the type name followed by `{ field: value, ... }`.
Fields may be separated by commas or newlines:

```kflat
val origin = Point { x: 0, y: 0 }

val unit = Point {
    x: 1
    y: 1
}
```

Every declared field must appear exactly once, and every initializer must have
the field's declared type. A literal with an unknown, duplicate, or missing
field is an error.

So is a literal whose name is no struct, reported at the name:

```console
$ komp check .
src/main.kf:3:13: error: unknown type `Piont`
        val q = Piont { x: 1, y: 2 }
                ^~~~~
```

A field written alone takes the local or parameter of the same name: `x` is
short for `x: x`. The two forms mix in one literal:

```kflat
fun at(x: int32, y: int32): Point {
    return Point { x, y }
}

fun on_the_axis(x: int32): Point {
    return Point { x, y: 0 }
}
```

A `:` with nothing after it is an error, not a default:

```console
$ komp check .
src/main.kf:11:26: error: field `y` needs a value after `:`; to take a local of the same name, drop the `:`
```

Fields are always named. `Point { 1, 2 }` is an error, so reordering a
struct's fields never silently swaps the values passed to it. A type with an
obvious order gives itself a constructor, `static fun new(x: int32, y: int32)`,
and is built with `Point.new(1, 2)`.

Struct literals work anywhere an expression is expected — as a function
argument, in a condition, as a return value:

```kflat
fun distance(p: Point): int32 { ... }

val d = distance(Point { x: 1, y: 2 })
```

In a condition, wrap the literal in parentheses so the `{` after it is read
as the body opener:

```kflat
if take_node(Node { v: 7 }) != 7 { ... }
```

## impl blocks

Methods live in `impl` blocks on the struct. The first parameter is `self`,
which is the receiver and is written implicitly:

```kflat
impl Point {
    fun norm(): int32 {
        return self.x * self.x + self.y * self.y
    }
}
```

Inside a method, `self.x` (or `self.y`) reads a field, and `self` refers to
the whole struct. A non-`mutating` method sees `self` as immutable; to write
fields, declare the method `mutating fun`:

```kflat
impl Point {
    mutating fun translate(dx: int32, dy: int32): void {
        self.x = self.x + dx
        self.y = self.y + dy
    }
}
```

A value method call checks its argument count and types just like a free
function call. Calling a name the receiver does not provide is an error.

A `static` method takes no `self` and is called on the type name:

```kflat
impl Point {
    pub static fun origin(): Point {
        return Point { x: 0, y: 0 }
    }
}

val p = Point.origin()
```

### The target has to be a type this crate declares

An `impl` block writes its methods into the target's namespace, so the target
has to name a struct or an enum, and it has to be one this crate declares:

```kflat
impl Greet { }        // error: `Greet` is a trait, not a type
impl NoSuchThing { }  // error: no type named `NoSuchThing`
impl String { }       // error: `String` is declared in crate `core`
```

A trait is the way to add a method to a type you do not own — including the
builtins, which no crate declares:

```kflat
trait Shout {
    fun shout(): String
}

impl Shout for String {
    fun shout(): String { return self.clone() }
}
```

## Private type, public method

A crate-private struct can still export methods. The method is visible in
dependent crates, but the type it is defined on is not — callers can invoke
it through a value they obtained, but they cannot name the type themselves:

```kflat
struct Widget {
    pub val value: int32
}

impl Widget {
    pub fun get(): int32 {
        return self.value
    }
}
```
