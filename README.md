# AltOrderReceipt v1.0

[配布ZIPをダウンロード](./AltOrderReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility workbench for ordered literal alternatives when moving
a text extraction or replacement workflow from a leftmost-longest POSIX
extended-regex engine to Python re's leftmost-first alternative order.
It preserves selected old match/replacement observations and protects
the candidate's other observations. It solves the exact minimum Kendall
inversion cost of an authorized rule reorder, with immovable slots.

## The failure mode

An extraction rule contains alternatives a and aa. POSIX ERE chooses the
longest whole match starting at the first possible position; Python re's
alternation tries branches in declaration order and accepts the first
complete match. Thus "aaaa" may produce two aa events or four a events,
depending on the engine/order. Even if all replacements produce identical
output text, the chosen branch ID, positions and match count can differ.
With a common literal suffix, a short matching prefix may not complete the
full match, so blindly sorting alternatives by length or requiring every
shorter alternative to follow the longer one is not a precise repair.
A nonoverlapping whole match also determines where the next scan resumes.
A change earlier in a line can change later occurrences.

AltOrderReceipt evaluates the entire nonoverlapping scan and replacement,
not the set of recognized strings. Each event records rule ID, complete
match and core literal, code-point and UTF-8 byte spans for full and core
matches, and literal replacement. It reports a witness for each required
rule precedence, distinguishes missing/early/extra matches from ordering
or fixed-slot conflicts, and never changes anything except the order of
explicitly movable candidate rows.

## Quick start

Python 3.12 or 3.13 standard library only for audit/apply/undo.
The optional real consumer for longest mode requires GNU grep (tested
3.11); first mode uses actual Python re. Unzip into a directory and choose
new output filenames:

    python alt_order_receipt.py audit examples/03-fixed-crossing-cost/old.tsv examples/03-fixed-crossing-cost/candidate.tsv examples/03-fixed-crossing-cost/cases.json examples/03-fixed-crossing-cost/control.json receipt.json

    python alt_order_receipt.py apply examples/03-fixed-crossing-cost/old.tsv examples/03-fixed-crossing-cost/candidate.tsv examples/03-fixed-crossing-cost/cases.json examples/03-fixed-crossing-cost/control.json receipt.json repaired.tsv

    python regex_consumer.py repaired.tsv examples/03-fixed-crossing-cost/cases.json observed.json

    python alt_order_receipt.py undo receipt.json repaired.tsv restored.tsv

Audit writes a receipt and returns 0 (ready) or 3 (hold, no allowed solution
within cost). Apply and undo return 0 on success. Invalid inputs, altered or
stale receipts, hold apply/undo, altered patched manifest or existing output
file return 2. Consumer returns 0 after writing observations or 2 on invalid
input/native failure. The scanner and optimizer work offline and without
grep; no external account, installation or paid dependency is needed for
the Python model. The optional consumer constructs escaped literal-only
regexes from validated data. It never evaluates a user-supplied regex, a
shell command, a replacement backreference string or external source file.
Integrate the repaired order into your real parser only after checking that
the actual pattern meets the supported subset and running real tests.

## Input format

Two UTF-8 TSV manifests (old and candidate). Exactly one row each of
mode, prefix, suffix, followed by 1–16 rule rows, in the intended alternative
order. A rule has four TAB-separated fields: rule, stable ID, nonempty
literal, literal replacement (possibly empty). No empty/missing literals
or duplicate literal/ID per manifest. Example, spaces shown only for
readability (actual tabs and empty settings in examples):

    mode    first
    prefix
    suffix
    rule    short    a     X
    rule    other    z     Z
    rule    long     aa    Y

Old mode is first or longest; candidate must be first. Common prefix/suffix
are literal context for the full match and can be empty; they are not part
of the core replacement. The old and candidate rules, IDs, contexts,
replacement values/order can differ, but the repair does not change any
of those except authorized candidate ordering. ID follows lowercase ASCII
letter then up to 31 lowercase ASCII letters, digits, underscores.
Prefix and suffix <=24 code points, literal 1–48, replacement 0–64.
Strings are case-sensitive and not normalized. Control/surrogate or
Unicode line/paragraph separator characters are refused. A newline is
not allowed inside a text row/literal. No BOM, bare CR, NUL or alternate
line separator in manifest, but LF/CRLF, final newline/no final newline,
blank and # comment lines allowed. 64,000 bytes per manifest.

Case JSON array of 1–24 rows, each exactly id (unique ID), text (0–320
Unicode code points, same character restrictions) and policy:

    [
      {"id":"legacy","text":"aa aa","policy":"old-full"},
      {"id":"protect","text":"z","policy":"candidate-full"}
    ]

old-full preserves exact old events and the rewritten text;
candidate-full preserves exact original candidate events and rewritten
text. There is no output-only escape hatch: equal rewritten text with
different matches/captures is still drift. Events use 0-based half-open
code-point and byte offsets relative to the **original row's UTF-8 text**.
Core is the selected literal; prefix/suffix are matched and preserved.
After every whole match scanning resumes at its end (nonoverlapping,
replacement text is not re-scanned). Replacements are literal strings, so
e.g. $1 or \g<1> stays literal. Each row is independently scanned with a
fresh cursor.

Control JSON exactly movable (array of unique candidate rule IDs, max 12)
and max_inversions (integer 0–120). Unlisted rows' positions and bodies
are fixed. Authorized rows may permute across their original slots; they
do not displace an immovable slot. Example:

    {"movable":["short","long"],"max_inversions":3}

Kendall inversions count all original pairs whose order reverses, including
crossings with immovable rows. This is the adjacent-swap distance between
the full permutations if intermediate permutations are unconstrained;
it is **not** a count of physical row-move operations that would keep
fixed slots at every intermediate step. The output itself preserves every
immovable slot. Allowed slot reorder may cross a fixed row, costing extra
inversions. 512,000-byte ordinary input limit; 32,000,000-byte receipt
limit. JSON duplicate keys, nonfinite constants, unexpected fields and
invalid types refused.

## Exact model and proof

For one original text, find every occurrence of each complete literal
prefix + branch + suffix, including overlapping occurrences. At the
current cursor, the earliest start with at least one available branch is
independent of their ordering. For first mode select the first declared
complete contender in that bucket; for longest mode select the longest
literal (same fixed prefix/suffix, and distinct literals cannot tie at
the same start). Then resume after the complete match. Replacements
modify only its core.

For a fixed desired event sequence:
1. At each required next start, the candidate's earliest available
   start must be identical. The target event (metadata including rule ID,
   spans, replacement) must be a complete candidate contender. No
   candidate match may remain after the final desired event. If any
   condition fails, no reordering can reproduce that event sequence.
2. In first mode, for a desired winning branch at a given start, its
   slot must precede every other **complete** contender at the same
   start. Extract directed precedence edges with case and start witnesses.
   The shared suffix is checked before constructing these edges.
3. These edges are necessary and sufficient: if satisfied, the first
   complete match at that earliest position equals the target event.
   Its end fixes the next cursor. Induction over the requested scan gives
   exactly the full event list and deterministic core replacement.
   Combine edges across all cases. Conflicting old/candidate requirements
   may create a cycle even if each alone is feasible.

Then solve a fixed-slot dynamic program. At prefix position p, the set of
already placed movable rules plus the immovable slots before p is known.
Append only a rule whose all predecessors are placed and whose slot is
permitted. Appending rule i adds the number of already placed rules whose
original index exceeds i (each inversion counted exactly once). The
minimum remaining suffix cost depends only on this state. Memoization
over (position, used movable bitset) finds the exact full inversion
minimum, number of minimum orders, and lexicographically smallest
minimum ID sequence. With m<=12 movable rules, at most (n+1)*2^m states;
a 12-movable all-free graph visits 4,096. An impossible relation/fixed
slot is hold; a true minimum above the budget is a separate hold reason.
No claim about unrestricted edits, unrecorded rows, or arbitrary regex.

The report contains old/candidate/target and repaired observations
(when ready), case/position precedence witnesses, independent infeasible
event evidence, minimal inversion cost/count and chosen order,
DP state count, exact input SHA-256 hashes and original candidate bytes.
Apply re-audits all inputs and requires the byte-exact canonical receipt.
The reordering only permutes original rule row bodies in movable slots;
the line ending at each physical slot, all fixed rows, comments/settings
and final newline presence stay identical. No-op is byte-identical.
Undo verifies the original digest, authorized reorder/cost, repaired
bytes/digest and restores exact original bytes. Hashes check integrity,
not sender authenticity. Keep receipts private; they contain supplied text
and candidate bytes. Do not use real personal information or secrets.

## Native consumer and comparison

First consumer compiles a stock Python re pattern with escaped prefix,
named capturing alternatives, and escaped suffix; uses actual finditer
span, named branch, and callable re.sub. It checks exact whole/core spans
and callable replacement. Longest consumer constructs an escaped literal
GNU ERE with one alternation, and uses fixed grep -a -n -b -o -E --
on synthetic UTF-8 rows via stdin and a C-locale isolated environment.
It reconstructs exact code-point/byte spans from grep's real byte offsets,
uniquely identifies the core by literal, and reattaches the declared
literal replacement. GNU grep only observes matches, does not perform the
substitution; that rendering is done by the consumer and independently
tested. All nonempty literals are escaped; no arbitrary regex or input
files passed to grep. Both consumers independently measure matching,
but share the event schema/render helper with the solver. The separate
oracle uses direct substring equality at every position, independent
byte offsets and output rendering; it exhaustively permutes movable
slots and independently counts reversed pairs.

- [Python re documentation](https://docs.python.org/3.12/library/re.html)
  explains the left-to-right complete-branch preference. [Linux
  regex(7)](https://man7.org/linux/man-pages/man7/regex.7.html) describes
  leftmost-longest matching. [GNU grep manual](https://www.gnu.org/s/grep/manual/grep.pdf#page=8)
  specifies only-matching and byte offsets. The actual native ports here
  are Python 3.12/3.13 and GNU grep 3.11 in C locale. These are existing
  engine behaviors; this project provides mixed preservation contracts,
  proof-generating precedence extraction, fixed-slot inversion optimization
  and byte-reversible repair.
- [mrab-regex](https://github.com/mrabarnett/mrab-regex) documents a POSIX
  mode for leftmost-longest behavior and named lists. Switching regex
  engines or sorting alternatives by length can be useful in some cases,
  but does not answer whether a specific permitted Python re order
  preserves protected candidate observations along with legacy behavior.
  This is a limited migration planner for fixed literal contexts, not a
  competing regex engine.

Comparisons are documentation-based with native Python and grep verification,
not exhaustive market research or patent claims. No comparison package
was installed/executed or external source code included.

## Verification

CPython 3.12.16 and 3.13.5, Linux, same GNU grep 3.11, both passed:

- Independent direct scanner and brute permutation oracle: 201 contracts,
  732 cases, 1,378 permutations; 942 permutation-wise equivalence checks
  of extracted constraints and exact target observations. 126 ready,
  75 hold (61 unavailable events, 13 precedence/fixed slots, one budget),
  116 no-op, 13 selected rows restored, 259 protected rows, 21
  collateral-veto permutations, 126 exact inverses. 49 distinct edge
  instances across solved/report contracts, 956 DP states, 3
  multiple-minimum contracts, 14 equal-output structural drifts.
- Independent generic precedence/fixed-slot optimizer validation:
  240 directed graphs, 40,278 permutations. 12 movable rules with a
  uniquely required reverse order, exact 66 inversions, plus unrestricted
  12-movable DP boundary with exactly 4,096 memo states.
- Actual native regression per runtime: 12,272 Python re scans (including
  replacement checks), 5,208 GNU grep scans across 119 launches; 9,680
  dense metacharacter and Unicode native scans included.
- Actual public CLI on 36 synthetic examples, 61 case rows: 22 apply/undo
  successes, 14 hold/application refusals, 94 native consumer CLI
  processes and 159 native row scans per runtime. Guards cover 21
  malformed manifests, 15 malformed casebooks, 11 malformed controls,
  36 consumer refusals, candidate-mode refusal, tampered/stale receipt,
  existing-output refusal, large valid 15,263,570-byte receipt apply/undo.

See verification/*.json and per-example outputs. From a separate ZIP
extraction, rename examples aside before fixture regeneration:

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Other regex syntax (quantifiers, anchors, assertions, backreferences,
groups inside branches, captures other than the selected literal,
case folding, normalization, flags, empty alternatives, arbitrary
replacement syntax), PCRE/ICU/other POSIX engines, overlapping extraction,
multi-line text, binary data, actual project integration, unrecorded
inputs and demand/performance are not verified/supported. Native GNU grep
verification is C-locale on exact UTF-8 literals, where competing matches
at a start are prefixes of one another, so byte and code-point length
order coincide. The model is not a general regex migration tool.
MIT license.
