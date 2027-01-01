# brix

Test helpers for Emela, distributed as a Pome: checks for Option values and property-based testing
with shrinking.

Named after **°Brix**, the scale a grower uses to measure a fruit's sugar content: how you judge
the quality of a Pome.

- Source path: `github.com/emela-lang/brix`
- Root name: `Brix`
- Requires: emela 0.29.0 or newer

## Usage

Add brix as a dependency used only by the tests (`[dev-dependencies]`):

```console
$ emela pome add --dev github:emela-lang/brix
```

A `[dev-dependencies]` Pome can only be imported from the test root `test/`, which `emela test`
and `emela check` read and `emela build` does not. Put the tests that use brix under `test/`:

```emela
# test/sort_test.emel
import Brix.Pbt.Gen
import Brix.Pbt.Property
import Sort

@test
fn sort_keeps_the_length() {
  Property.check(Gen.list(Gen.int()), |xs| {
    assert List.length(Sort.sort(xs)) == List.length(xs)
  })
}
```

```console
$ emela test
running 1 test
test SortTest.sort_keeps_the_length ... ok

test result: ok. 1 passed; 0 failed; 0 filtered out
```

A failing property is shrunk to a smaller counterexample, and the test fails with the seed to
reproduce it:

```text
defect: Property failed (seed=20261013 case=9 case_seed=292983060 size=9)
original: [-854397770, -2143511092, -2141573835]
counterexample: [0, 0, 0]
shrink_attempts=9 limit=1000
defect: assertion failed: List.length(xs) < 3
  left: 3
 right: 3
```

(for `assert List.length(xs) < 3`)

## Modules

| Module | Contents |
|---|---|
| `Brix.Assert` | `some(value)` returns the contents of `Some` and fails on `None`; `none(value)` fails on `Some`, showing its contents |
| `Brix.Pbt.Gen` | `Gen[A]` generators and their shrink trees: `int`, `int_between`, `bool`, `string`, `element`, `one_of`, `frequency`, `constant`, `map`, `pair`, `list`, and `sample` to run one |
| `Brix.Pbt.Property` | `check(gen, f)` runs `f` on generated values; `check_with(gen, config, f)` with a `Config` (`seed`, `cases`, `max_size`, `shrink_limit`) |

Generators are pure values driven by a seed (xorshift32), so a run is the same on every target and
every time. An error or a defect in `f` fails the case; a failing generator is reported apart from
a failing property.

## Generators

`Gen.element(values)` picks a value from a list and `Gen.one_of(gens)` a generator, all equally
often. `Gen.frequency(weighted)` takes pairs of a weight and a generator, and picks in proportion to
the weights. All three shrink toward the first in the list, so put the simplest there. A recursive
value then shrinks to a leaf:

```emela
# test/calc_test.emel
import Brix.Pbt.Gen.{Gen}
import Brix.Pbt.Property
import Calc.{Expr, Number, Subtract}

fn expr(depth: Int) -> Gen[Expr] {
  number = Gen.int_between(0, 99) |> Gen.map(|n| Number(n))
  if depth == 0 {
    number
  } else {
    sub = expr(depth - 1)
    subtract = Gen.pair(sub, sub) |> Gen.map(|(a, b)| Subtract(a, b))
    Gen.frequency([(1, number), (2, subtract)])
  }
}

@test
fn parse_reads_back_what_print_writes() {
  Property.check(expr(4), |e| {
    assert Calc.parse(Calc.print(e)) == e
  })
}
```

`depth` ends the recursion: a generator is built in full before it makes a value.

`Gen.string()` makes text of up to `size` code points. Most are printable ASCII; the others are
control characters, combining marks and the rest of Unicode. To choose the characters, join a list
of them:

```emela
Gen.list(Gen.element(["a", "b", ","])) |> Gen.map(String.concat)
```

## Testing

brix tests itself with the tests under `test/`:

```console
$ emela test
$ emela test --target native
```
