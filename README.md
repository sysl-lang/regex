# regex

Regular expressions for sysl, written in pure sysl and searched in **linear time**: a search costs
O(text × pattern) whatever the pattern, because the engine simulates a Thompson NFA breadth-first and
never backtracks. `(a*)*b` against a long run of `a`s finishes as fast as `ab` does. Placing groups
inside a match is polynomial too ([Where groups fall](#where-groups-fall)). There is no C.

The pattern language today is **PostgreSQL's advanced regular expressions** (ARE, PostgreSQL 17
§9.7.3), including the flags string (`c i n m p s w x t q g`), embedded options `(?i)`, the `***=`
and `***:` directors, comments `(?#…)`, bracket expressions with named classes, `[.x.]` and
`[=x=]`, `\d \s \w` and their negations, and the constraints `\A \Z \m \M \y \Y`. Which match is
found follows PostgreSQL: the earliest start, then the longest when the pattern is greedy and the
shortest when it is not. Text is matched by code point; every offset the API answers is a byte offset.

The end goal is RE2: RE2's syntax as the default front end, and RE2's family of engines behind the
same program. See [RE2: present and planned](#re2-present-and-planned).

```
dependencies {
  regex { git = "github.com/sysl-lang/regex", version = "0.1.0" }
}
```

## Use

```sysl
import sh.sysl.regex.Regex

val re = Regex.compile("(\\w+)@(\\w+)", "").unwrap()

re.is_match("mail bob@host")                    // true
re.find("mail bob@host")                        // Some(Span(5, 13))
re.captures("mail bob@host").unwrap().group(2)  // Some("host")
re.replace_all("a@b c@d", "\\2@\\1")            // "b@a d@c"
for s in re.find_all("a@b c@d")                 // Span(0, 3), then Span(4, 7)
    println(s"${s.start}..${s.end}")
Regex.compile(",\\s*", "").unwrap().split("a, b,c")  // ["a", "b", "c"]
```

## API (`sh.sysl.regex`)

| | |
|---|---|
| `Regex.compile(pattern, flags) -> Result[Regex, RegexError]` | a PostgreSQL flags string; `compile_with(pattern, RegexFlags)` takes parsed flags (`regex_flags`, `regex_default_flags`) |
| `is_match(text) -> bool` | a match anywhere |
| `find(text)`, `find_at(text, byte) -> Option[Span]` | the first match's byte extent; from an offset, assertions still see the whole text |
| `captures(text)`, `captures_at(text, byte) -> Option[Captures]` | the match with its groups: `start`, `end`, `span`, `text`, `len`, `group(k)`, `group_span(k)`, `expand(repl)` |
| `find_all(text) -> Matches` | an iterator of `Span`s; after an empty match the search moves one character on |
| `replace(text, repl)`, `replace_all(text, repl)` | `\1`–`\9`, `\&` (the whole match) and `\\` in `repl` |
| `split(text) -> Buf[string]` | cut at each match, as PostgreSQL's `regexp_split_to_array` |
| `RegexError(reason, offset, message)` | `reason` is a `RegexReason` (`name()` gives a stable snake_case word); `offset` is the code point of the pattern where it was found |

A `RegexSubject` (`regex_subject(text)`) prepares a text once for many searches through
`Regex.find(subject, from)`, which answers code-point positions in a `RegexMatch`.

**`sh.sysl.regex.similar`** is SQL's `SIMILAR TO` (ISO/IEC 9075-2 §8.6): `similar_to_regex(pattern,
escape)` translates a pattern into the anchored ARE it stands for, and `similar_to_match(text,
pattern, escape)` answers whether the whole text matches.

Limits: a bound `{m,n}` is at most 255, parentheses nest at most 256 deep, and a pattern whose
compiled program would pass 100,000 instructions is refused as `TooComplex` rather than built.

## Deliberately absent

**Back references** (`\1` in a pattern) and **lookaround** (`(?=…)`, `(?!…)`, `(?<=…)`, `(?<!…)`)
are refused with `RegexReason.Unsupported`. Matching back references is NP-hard, and lookaround breaks
the one-pass automaton; either would give up the linear-time guarantee that is this package's point.
RE2 leaves them out for the same reason.

## Where groups fall

In a pattern whose groups can split a match more than one way, groups are placed as PostgreSQL places
them (the dissection in its `regexec.c`), once the match's extent is known. A concatenation is cut where
its left part's longest share ends, or its shortest when the left part prefers the shortest match
(§9.7.3.5's greediness rules); items without groups whose greediness agrees count as one part. An
alternation takes its first branch that spans its share. `x{m,n}` with `m ≥ 1` is `x{m-1,n-1}x`, the
group in the last `x`; `x*` and `x{0,n}` are split into non-empty iterations from the left, each as
long as it can be (as short, when `x` prefers the shortest match). A repeated group reports its last
iteration only. `(a|ab)(c|bcd)(d*)` on `abcd` gives `ab`/`c`/`d`, and `(a*?)(a*)$` on `aaa` gives
``/`aaa`.

**Cost.** Dissection runs only when groups are asked for (`captures`, `replace`) and the pattern has
some; `is_match`, `find`, `find_all` and `split` stay O(text × pattern). Each concatenation or
alternation costs one forward run of its left part and one backward run of its right part over its
share, so dissecting a match costs O(text × pattern × nesting depth); a repetition holding a group
adds one forward run per iteration, up to O(text² × pattern), as in PostgreSQL. Nothing backtracks.

## RE2: present and planned

Present: linear-time matching with captures (RE2's NFA/Pike VM); leftmost-longest extent; the ARE
syntax; case folding beyond ASCII; Unicode-aware named classes; a program size limit.

Planned: the RE2/Perl syntax front end, as the default (`Syntax` is the seam; `Are` stays as a mode);
named groups `(?P<name>…)`; Unicode classes `\p{…}`; `RegexSet` (many patterns in one pass);
leftmost-first (Perl) match semantics beside leftmost-longest; and RE2's faster engines behind the same
program — a lazy DFA for match and extent, one-pass for anchored captures, bit-state backtracking
for small inputs, and literal-prefix prefilters.

## Tests

`sysl test .` runs 148 tests: random flat, nested and deep patterns whose extents are checked against
a backtracking reference and whose groups against a brute-force application of PostgreSQL's
dissection rules, both written in the test file; group placements PostgreSQL 16 answers; random
`SIMILAR TO` wildcard patterns against a recursive reference; PostgreSQL's documented examples;
every error reason; pathological patterns that take a backtracking matcher exponential time; and
each API function. The suite also passes under AddressSanitizer
(`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`, `instrumented: address (1 binary)`).

## Licence

ISC — see [LICENSE](LICENSE).
