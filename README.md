# NumfmtScaleReceipt 1.0

[配布ZIPをダウンロード](./NumfmtScaleReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Audit a GNU numfmt display/conversion policy migration: SI vs IEC factors, suffix interpretation, signed rounding, explicit precision, threshold carry and physical value represented when the printed number is read back. Choose the minimum permitted policy edit preserving explicit observations, cross-check an exact rational model against actual GNU numfmt, and fail closed whenever they disagree.

日本語（配布ZIP内: README.ja.md） · Evidence and validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE)

## Try offline

Existing trusted GNU numfmt **9.7**, LC_ALL=C and locale charmap ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). Other versions/locales held. No installs, network, accounts, API fees, arbitrary command flags, user file inspection or modification. All operands synthetic numeric line snapshots via stdin.

    python3 -B numfmt_scale.py plan examples/01-si-versus-iec-input.json --out receipt.json --export replay
    python3 -B numfmt_scale.py check examples/01-si-versus-iec-input.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-bins > actual.json
    cmp actual.json replay/trace.json
    cmp actual-bins/Main.bin replay/Main.bin

Use fresh paths. In first example 1K/2K with SI decode to 1000/2000; IEC candidate decodes 1024/2048. One permitted policy edit restores old output. See examples/index.json and walkthrough/.

## Important real boundary

This tool does not assume binary floating behavior equals decimal intent. GNU9.7/C observed **1.20** with no scaling, default precision and round=from-zero giving **1.21** instead of exact decimal 1.20, rc0. That scenario is marked hold_native; native bytes and exact rational expectation retained as evidence, no success export. This is a real observed model/native difference, not a claim about all machines or versions.

- from=si interprets K/k as 1000, IEC as 1024, IEC-i requires the i suffix when a prefix is present. from=auto recognizes single-letter SI and double-letter IEC-i. Output SI uses lowercase k, IEC uses K, IEC-i Ki. Other supported prefixes M/G/T; suffixless numbers accepted in all modes.
- Exact physical input = parsed value × from_unit. Output target value = physical input / to_unit. Read printed token in the declared output scale and multiply by to_unit; delta = readback − physical input. Fractions retain exact numerator/positive denominator.
- Rounding: up toward +∞, down toward −∞, from-zero away, towards-zero toward zero, nearest half away from zero at the internal quantization. With scaling and default precision GNU9.7 internally rounds mantissas with |x|<10 to a tenth then may print an integer (half-even final display); e.g. 0.5, -0.5, 2.5 → 0, -0, 2 in default SI, whereas explicit "%.0f" nearest → 1,-1,3. Signed zero display can differ from internal exact zero.
- Explicit precision in scaled mode controls final decimal places; internal precision limited by 3 × scale exponent, so subprefix values can first round to integer even with "%.2f". Rounding carry to 1000/1024 promotes prefix. Unscaled default preserves numeric input's fractional digit count; a suffix resets that default to zero. Exact rational model includes these rules; native floating discrepancies are quarantined.
- Missing final LF is preserved. Incompatible known suffixes produce GNU --invalid=fail rc2, retained invalid row and diagnostic, no usable partial output. The tool distinguishes this from a model mismatch.
- Readback loss can be nonzero despite a successful native/model byte match. Zero net sum can hide opposite-signed per-row deltas; lock exact_count, loss_count or full parts if needed.

## Contract

Exactly version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{"old":{"from":"si","to":"none","round":"nearest","precision":null,"from_unit":1,"to_unit":1,"source":"A","locale":"C"},
        "choices":[{"from":"iec","to":"none","round":"nearest","precision":null,"from_unit":1,"to_unit":1,"source":"A","locale":"C"},
                   {"from":"si","to":"none","round":"nearest","precision":null,"from_unit":1,"to_unit":1,"source":"A","locale":"C"}]}],
      "fixtures":{"Main":{"streams":{"A":"314b0a324b","B":"","C":"","S":"","O":""},"probes":["0a","30","4b"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Integer version1, steps1–48 each old/choices1–5 distinct, first candidate, old not auto-permitted. Fixtures1–6 exactly streams/probes. Required A/B/C/S/O even lowercase hex, max128 bytes each, initial sum≤512. At most16 numeric line tokens each. Grammar: optional minus, 1–15 decimal digits or leading-dot fraction, optional fraction of1–3 digits; optional k/K/M/G/T with optional i; no whitespace/empty lines/+ sign/exponent/trailing period. Missing LF allowed; empty stream allowed. A/B/C/S fixed, O starts fixture O then previous verified output. 0–16 distinct nonempty hex probes of1–8 bytes. IDs ASCII letter then up to31 alphanumeric/underscore/hyphen. JSON max6,000,000 bytes, invalid/duplicate/unknown keys and nonfinite constants rejected.

Policy exact keys:
- from: none, si, iec, iec-i, auto. to: none, si, iec, iec-i.
- round: up, down, from-zero, towards-zero, nearest.
- precision: null default or strict integer0–3, generated --format=%.Nf.
- from_unit/to_unit: strict integer1–1024, generated native options.
- source: A/B/C/S/O (whole selected snapshot piped via stdin).
- locale: C only.

Physical |input|≤10^12 per row, above means scope limit; no output truncation. No arbitrary data grammar, flags, format/padding, custom suffix, locale, delimited table fields or other command.

## Observations / evidence

Stage0 initial O; stage n after step n. status, output_hex (verified native output), size, valid_utf8, lf_count, nul_count, counts, exact_count, loss_count, delta_sum, invalid_count, parts, diagnostic, mismatch. Parts: source and rows (index, half-open input/output byte spans including LF if physically present, terminated, original token text, expected token, status, physical_input, converted, physical_rendered, delta, exact, scale power, internal rounding precision, display precision, suffix). Rational values use [numerator, positive denominator], reduced. Nonzero delta is represented-value loss, not an execution error. Invalid rows show incompatible suffix and expected echo; their numeric fields null. Any genuine mismatch shows both exact model expected bytes and native actual bytes without offering a selected binary. Model-derived physical values are not native internal floating measurements.

1–60 unique views, at least one hard. Exact id/fixture/stage/metric/target (+probe for count). target old retains old, candidate retains initial candidate, soft ranks only. Metrics state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count/parts/exact_count/loss_count/delta_sum/invalid_count/diagnostic. Exact equality including list order and ratio. Use output_hex for rendered bytes, parts for individual losses and source provenance, not aggregate cancellation alone.

## Minimum edit, fail-closed

Old/current replay first. Any evaluated model/native discrepancy or unsupported runtime → hold_native. Old/current incompatible suffix → hold_reference_invalid. Reference domain/output bound → hold_reference_limit. Other incompatible or out-of-domain vectors excluded. Increasing edit count, complete entire first feasible depth, rank by # declared observations changed from candidate then full index vector lexicographic. --cap1–10,000 including initial candidate; old not counted. Unfinished depth hold_cap; all options exhausted hold_infeasible. Actual invocation timeout4s; no total time promise. Stage output max2,048 bytes; not truncated success.

Exit0 match/repair, 3 hold, 2 invalid/I/O/receipt bound/check failure. Receipt includes contract canonical SHA256, runtime, reference traces/targets, selected evidence on success. check recreates entire receipt even for valid holds; not signature. Success export standalone replay.py, recipe/trace/observations JSON, raw fixture bins; replay actually calls pinned numfmt, binds no output on hold. Fresh output paths only. Receipt contains supplied bytes, avoid sensitive data.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Only small finite numeric tokens and pinned runtime with rational model. No general bit-identical behavior across platforms, obscure prefixes, large values, other locale/formats, financial advice, performance or market novelty/demand guarantee. See VALIDATION.md.

Copyright: NumfmtScaleReceipt contributors. Shared MIT scaffold derived from UniqRunReceipt, TabStopReceipt, FoldColumnReceipt, TacBoundaryReceipt, TailWindowReceipt; original notices retained.
