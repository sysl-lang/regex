# regex

Regular expressions for sysl, written in pure sysl and searched in **linear time**: a search costs
O(text × pattern) whatever the pattern, because the engine simulates a Thompson NFA breadth-first and
never backtracks. `(a*)*b` against a long run of `a`s finishes as fast as `ab` does. Placing groups
inside a match is polynomial too ([Where groups fall](#where-groups-fall)). There is no C.

Two pattern languages share one engine. The default is **RE2's syntax**
([RE2 wiki: Syntax](https://github.com/google/re2/wiki/Syntax)), matched **leftmost-first** as Perl
and RE2 match: of the matches that start earliest, the one the alternation order and the quantifiers'
greediness prefer, its groups where that way of matching puts them. The other is **PostgreSQL's
advanced regular expressions** (ARE, PostgreSQL 17 §9.7.3), with its flags string
(`c i n m p s w x t q g`), the `***=` and `***:` directors, `[.x.]`, `[=x=]` and the constraints
`\A \Z \m \M \y \Y`, matched as PostgreSQL matches: the earliest start, then the longest when the
pattern is greedy and the shortest when it is not, groups placed by PostgreSQL's dissection. Text is
matched by code point; every offset the API answers is a byte offset.

```
dependencies {
  regex { git = "github.com/sysl-lang/regex", version = "0.3.0" }
}
```

## Use

```sysl
import sh.sysl.regex.Regex

val re = Regex.compile("(?P<user>\\w+)@(?P<host>\\w+)").unwrap()

re.is_match("mail bob@host")                       // true
re.find("mail bob@host")                           // Some(Span(5, 13))
re.captures("mail bob@host").unwrap().name("host") // Some("host")
re.replace_all("a@b c@d", "$2@${user}")            // "b@a d@c"
for s in re.find_all("a@b c@d")                    // Span(0, 3), then Span(4, 7)
    println(s"${s.start}..${s.end}")
Regex.compile(",\\s*").unwrap().split("a, b,c")    // ["a", "b", "c"]
Regex.compile("a|ab").unwrap().find("ab")          // Some(Span(0, 1)): leftmost-first
Regex.compile_are("a|ab", "").unwrap().find("ab")  // Some(Span(0, 2)): PostgreSQL's longest
```

## API (`sh.sysl.regex`)

| | |
|---|---|
| `Regex.compile(pattern) -> Result[Regex, RegexError]` | RE2's syntax under RE2's default options |
| `Regex.compile_are(pattern, flags)` | a PostgreSQL ARE under a PostgreSQL flags string |
| `Regex.compile_with(pattern, RegexFlags)` | explicit options: `regex_default_flags()` (RE2's), `regex_are_default_flags()`, `regex_are_flags(string)`; set `syntax`, `icase`, `dot_stops_nl`, `anchors_at_nl`, `ungreedy`, `literal`, and `longest` for RE2's `longest_match` (leftmost-longest under RE2's syntax) |
| `is_match(text) -> bool` | a match anywhere |
| `find(text)`, `find_at(text, byte) -> Option[Span]` | the first match's byte extent; from an offset, assertions still see the whole text |
| `captures(text)`, `captures_at(text, byte) -> Option[Captures]` | the match with its groups: `start`, `end`, `span`, `text`, `len`, `group(k)`, `group_span(k)`, `name(n)`, `name_span(n)`, `expand(repl)` |
| `group_names() -> Buf[Option[string]]`, `group_index(name)` | each group's name by number (`None` for group 0 and unnamed groups) |
| `find_all(text) -> Matches` | an iterator of `Span`s; after an empty match the search moves one character on |
| `replace(text, repl)`, `replace_all(text, repl)` | RE2's syntax: `$n`, `${n}`, `${name}` and `$$` in `repl`, as Go's RE2-based `regexp` (a `$` not starting a reference stays as written; an unknown group gives nothing). ARE: `\1`–`\9`, `\&` (the whole match) and `\\` |
| `split(text) -> Buf[string]` | cut at each match, as PostgreSQL's `regexp_split_to_array` |
| `RegexError(reason, offset, message)` | `reason` is a `RegexReason` (`name()` gives a stable snake_case word); `offset` is the code point of the pattern where it was found |
| `regex_unicode_version()` | the Unicode version of the `\p{…}` tables, `18.0.0` |

**RE2's syntax, as written here.** Literals; `\x7F`, `\x{10FFFF}`, octal `\123` and `\0`, `\a \f
\t \n \r \v`, `\Q…\E`, any ASCII punctuation escaped. Classes `[…]`, `[^…]` (which match a newline),
the ASCII classes `[[:alpha:]]` and `[[:^alpha:]]` (all fourteen RE2 names), the ASCII Perl classes
`\d \s \w` and their negations, and the Unicode classes `\pL`, `\p{Greek}`, `\p{Lu}`, `\p{Any}`,
`\PL`, `\P{…}`, `\p{^…}` — every general category, one-letter category group and script of Unicode
18.0.0. `^ $` (text ends, or lines under `m`), `\A \z`, ASCII `\b \B`. Flags `i m s U`, negated with
`-`, as `(?flags)` to the end of the group or `(?flags:re)`. Groups `(re)`, `(?:re)`, `(?P<name>re)`
and `(?<name>re)` (names of ASCII letters, digits and `_`). Repetition `* + ? {n} {n,} {n,m}` up to
1000, their lazy forms `*?` and the rest; a `{` not starting a bound is literal. Refused as RE2
refuses them: a repetition of a repetition, possessive forms included (`a**`, `a*+`:
`RepetitionOperator`), `\Z`, `(?#…)`; and, as `Unsupported`, back references, lookaround and `\C`.

A `RegexSubject` (`regex_subject(text)`) prepares a text once for many searches through
`Regex.find(subject, from)`, which answers code-point positions in a `RegexMatch`.

**`sh.sysl.regex.similar`** is SQL's own regular expressions; see
[SQL's SIMILAR](#sqls-similar).

Limits: a bound `{m,n}` is at most 1000 under RE2's syntax and 255 under ARE, parentheses nest at most 256 deep, and a pattern whose
compiled program would pass 100,000 instructions is refused as `TooComplex` rather than built.

## SQL's SIMILAR

`sh.sysl.regex.similar` has the predicate `text SIMILAR TO pattern ESCAPE escape` (ISO/IEC 9075-2
§8.6) and the function `SUBSTRING(text SIMILAR pattern ESCAPE escape)`, each by translation into an
ARE.

```sysl
import sh.sysl.regex.similar.{SimilarSubstring, similar_substring, similar_to_match}

similar_to_match("foobar", "%(o|x)b%", "")            // Ok(true)
similar_substring("foobar", "%#\"o_b#\"%", "#")       // Ok(Some("oob"))
similar_substring("foobar", "#\"o_b#\"%", "#")        // Ok(None): the pattern must match all of it

val id = SimilarSubstring.compile("%-#\"[0-9]+#\"-%", "#").unwrap()
id.find("ab-12-cd")                                   // Some("12")
```

| | |
|---|---|
| `similar_to_match(text, pattern, escape) -> Result[bool, RegexError]` | whether the whole text matches |
| `SimilarTo.compile(pattern, escape)`, `is_match(text)` | the same, compiled once for many texts |
| `similar_to_regex(pattern, escape) -> Result[string, RegexError]` | the anchored ARE the pattern stands for |
| `similar_substring(text, pattern, escape) -> Result[Option[string], RegexError]` | what the pattern's middle part matches, a view of `text`; `None` where the pattern does not match the whole text |
| `SimilarSubstring.compile(pattern, escape)`, `find(text)`, `find_span(text) -> Option[Span]` | the same, compiled once for many texts; its text or its byte extent |
| `similar_substring_regex(pattern, escape)` | the anchored ARE, whose group 1 is the middle part |

The escape followed by `"` is a separator, and a substring pattern holds exactly two. They divide it
into three patterns that stand alone: any may be empty, a `|` reaches no further than its part, and
parentheses and brackets close within the part that opens them. The first part takes the shortest
beginning of the text that lets the rest match, then the third takes the shortest end, and the middle
is everything between: SQL:2003's rule and PostgreSQL's. PostgreSQL also accepts one separator or
none; the standard does not, and here that is `RegexReason.SimilarSeparator`. The escape is exactly
one character, of any width, and anything else is `SimilarEscape`.

A substring costs O(text × pattern), like any search here: one pass to match and a fixed number to
place the parts, whatever the parts contain.

## Deliberately absent

**Back references** (`\1` in a pattern) and **lookaround** (`(?=…)`, `(?!…)`, `(?<=…)`, `(?<!…)`)
are refused with `RegexReason.Unsupported`. Matching back references is NP-hard, and lookaround breaks
the one-pass automaton; either would give up the linear-time guarantee that is this package's point.
RE2 leaves them out for the same reason.

## Where groups fall

Under RE2's syntax a group holds what it matched in the leftmost-first way of matching (or, with
`longest`, in the first way by priority that reaches the longest end); the Pike VM carries each
thread's groups, so this costs nothing beyond the search. The rest of this section is ARE's.

Under ARE, in a pattern whose groups can split a match more than one way, groups are placed as PostgreSQL places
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

Present: RE2's syntax as the default front end, ARE as a mode (`Syntax.Re2`, `Syntax.Are`);
leftmost-first matching with its groups in one pass (RE2's NFA/Pike VM), and leftmost-longest under
the `longest` option; named groups; Unicode classes `\p{…}` from generated Unicode 18.0.0 tables;
case folding beyond ASCII, scoped by `(?i:…)`; RE2's repetition limit of 1000 and a program size
limit.

Planned: `RegexSet` (many patterns in one pass); RE2's faster engines behind the same program — a lazy
DFA for match and extent, one-pass for anchored captures, bit-state backtracking for small inputs,
and literal-prefix prefilters; and RE2's remaining options (`never_nl`, `posix_syntax`,
`word_boundary`, `perl_classes` off).

## Tests

`sysl test .` runs 238 tests: random flat, nested and deep patterns whose extents are checked against
a backtracking reference and whose groups against a brute-force application of PostgreSQL's
dissection rules, both written in the test file; the same random patterns under RE2's syntax, whose
leftmost-first (and, with `longest`, leftmost-longest) extents and groups are checked against the
backtracking reference's priority order; each RE2 syntax feature, every general category, Unicode
class form and ASCII class, the examples RE2's `re2.h` documents (RE2 is BSD-3-Clause, Copyright
2009 The RE2 Authors; no RE2 test data is vendored), and every RE2 error reason; group placements
PostgreSQL 16 answers; random
`SIMILAR TO` wildcard patterns against a recursive reference; random `SUBSTRING … SIMILAR` patterns
against the standard's rule applied cut by cut; PostgreSQL's documented examples;
every error reason; pathological patterns that take a backtracking matcher exponential time; and
each API function. The suite also passes under AddressSanitizer
(`SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .`, `instrumented: address (1 binary)`).

## Licence

The code is ISC — see [LICENSE](LICENSE). The generated Unicode tables (`sh/sysl/regex/ucd.sysl`)
are Copyright © 1991-2026 Unicode, Inc., used under the Unicode License v3 — see
[LICENSE-UNICODE](LICENSE-UNICODE).

## Regenerating the Unicode tables

`sh/sysl/regex/ucd.sysl` is generated; never edit it by hand. With `UnicodeData.txt` and
`Scripts.txt` from `https://www.unicode.org/Public/<version>/ucd/` in one directory, run at the
repository root:

```
sysl run tools/unicode -- <version> <ucd dir> sh/sysl/regex/ucd.sysl
```

then update the version assertion in `re2_tests.sysl` and run `sysl test .`.
