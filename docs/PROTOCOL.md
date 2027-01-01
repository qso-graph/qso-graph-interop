<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Protocol evidence and behavior

## Source pins

| Application | Released tag | Commit | Definition |
| --- | --- | --- | --- |
| WSJT-X | `v3.0.2` | `ccdfaf3c1c109010d15399674ce278167cfde848` | [Network/NetworkMessage.hpp](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp) |

WSJT-X was fetched from its official repository, `https://github.com/WSJTX/wsjtx` (where WSJT-X 3 is
released; the older SourceForge repository ends at 2.7.0), using the released tag `v3.0.2`. Its
`Network/NetworkMessage.hpp` and `Network/NetworkMessage.cpp` are byte for byte the same as at
`wsjtx-2.7.0` (SourceForge, commit `b4f9a431bcf6449df8f37b56de79d48b665b044c`), so this library
implements WSJT-X 2.7.0 and 3.0.2 alike. The annotated tag object is
`d2d9c46a1e5061a8ab489ebf473e71fa070dc4e7`.

SHA-256 of the definitions:

```text
fd73b7f92fc0f66ea8f12a147b59a6072408c24656735d59df772dc55a5eeb62  WSJT-X NetworkMessage.hpp
```

Qt's stream operators establish types beyond the headers' abbreviated description. These are
pinned to Qt `v5.4.2`: [QDate/QTime/QDateTime](https://github.com/qt/qtbase/blob/v5.4.2/src/corelib/tools/qdatetime.cpp),
[QTimeZone](https://github.com/qt/qtbase/blob/v5.4.2/src/corelib/tools/qtimezone.cpp),
and [QColor](https://github.com/qt/qtbase/blob/v5.4.2/src/gui/painting/qcolor.cpp).
The implementation is Rust; upstream C++ is not compiled or shipped here.

## Specification and public API

The implementation follows [QGI-SPEC-001 0.3.0](../spec/QGI-SPEC-001.md), Annex A's common
fields, Annex B revisions 1–3 for WSJT-X, Annex D revision 1 for N1MM, Annex E revision 1 for fldigi, and Annex I revision 1 for event carriage. The source pins
above remain the native-layout evidence. No upstream source was fetched during this alignment.

The family-independent core exports `Event`, `Context`, neutral text/integer/time/binary64 values,
radio labels, hops, class-native evidence, `Codec`, `Profile`, outcomes, skips, limits, and errors.
It imports no family. Default features select `wsjtx`, `n1mm`, `fldigi`, `qgi`, and `serde`; disabling default features
builds and tests the core alone. `conformance` exports the vector runner and hash, round-trip,
truncation, limit and fuzz helpers. The `serde` feature enables serde traits on neutral values and events. The core retains serde_json
for the preserved JSON value model and bounded JSON format, including with serde integration off.

`Codec::decode` returns an ordered collection of events and skip notices or one atomic error.
The caller supplies a session key, observer context and optional expiry input. `Limits` declares
message, field, event, session, template and dependency budgets. WSJT-X, N1MM, and qgi have no semantic
session state. `reset` resets one session or all sessions. The optional `Codec::stream` capability decodes borrowed input without an async runtime.
Each `StreamStep` retains its consumed count even on errors. Continue draining after `Frame`
or `Discarded`; only `NeedMore` requires additional input. QGI TCP exposes this capability;
UDP and native datagram codecs do not. The external implementation in `tests/core.rs` proves the open
trait with bounded session state and planted atomic failures.

`encode_commands` constructs a nonempty ordered request plan from common fields, operation,
target `wire_id`, and typed encoding options. Each request carries optional response metadata;
planning implies neither transmission nor atomic execution. The single-request convenience
`encode_command` rejects batches longer than one. QGI uses the separate `EventCarriage::encode_event`
capability with `PublicationOptions`; native encoding methods reject QGI events. `reencode` separately validates observed native evidence; WSJT-X canonicalizes booleans, and N1MM returns exact original XML bytes.
`Event::native_bytes` retrieves exact original bytes. Decoding and encoding never perform I/O.
`Profile` supplies family interpretation and producer validation through public core APIs.
Both traits stay open and object-safe. Each operation has one required metadata-aware method.
`VerifyOptions` carries association only; decoding context, session, expiry, and structured output
remain in `DecodeOptions`. `DecodeMetadata::extension_metadata` and the corresponding encoding
escape hatch support external codecs. Family errors remain typed sources of the non-exhaustive
core error. Use `Error::category()` for inspection; display strings are diagnostic and unstable.

## WSJT-X mapping

The original 17 types and schemas 1–3 use Annex B's wire order, optional contiguous tails, radio identifier,
text wrappers, time resolution, integer range and sentinels. Unknown versions stop after schema;
unknown types stop before ID. Admission order is size, magic, schema, type, then body. QString
length checks distinguish oversized bounds, malformed odd counts and truncated payloads.

Observed events preserve exact datagrams, including noncanonical booleans and extensions.
Optional `native.message` uses the Annex B catalog, with separate structured-view comparisons.
The producer profile checks that complete view against the decoded native representation.
`Profile::verify` returns `verified` or `unavailable` separately from the event and applies the
mapping-revision outcome table. Unsupported command mappings are never encoded.

The sending types are 0, 3, 4, 6–9, 11, 13–16 and revision 2 type 18. Schema defaults to 3 and accepts integers 1–3.
Missing arguments or wire IDs, optional-tail holes, incorrect text wrappers, unsupported argument
combinations and wire-range violations return `invalid_value`. The common view never derives
callsigns, locators, observer identity or a WSPR mode from text or IDs.

## Event JSON and carriage

`parse` checks the frame limit before allocating. Its bounded container parser delegates
string/Unicode and numeric scalar syntax to serde_json. Building maps explicitly rejects duplicate
members at every depth and preserves ordinary event keys that coincide with serde_json's private
arbitrary-precision-number marker. This small framing layer is needed for those two guarantees and
for resource admission before map/array growth; it does not replace serde's scalar encoding.
`parse` is the byte-bounded reader entry point. Serde deserialization of `Event` also delegates
to it after acquiring the raw JSON record from the deserializer. `Event::from_value` enforces
general-record depth, numeric-token, compact-size, and reader semantic admission. Derived
`Serialize` preserves that value; it does not establish authored publication or verified evidence.
`Event::PartialEq` compares representation, and `Event::semantic_eq` applies specification equality.
`write` takes `PublicationOptions` with `PublicationMode::Preserved` or `Authored`, an optional
original-family profile, and `VerifyOptions`. Strict authored validation without a family verifier
does not establish verified evidence. Parser, catalog, and validation internals are private.
`integer_i64`, `integer_u64`, and `semantic_eq` remain public support utilities for external codecs.

Carriage containers have depth at most 32, with at most 65,536 total object members and array
elements. The general event reader uses the same depth and number bounds and a 1,048,576-element
bound, implied by its record-byte bound. This permits Annex B's large raw-text structured views
without applying Annex I's separate carriage limit to native observations.
Numeric tokens have at most 128 bytes. Strings are bounded by the transport frame limit. Each
context has a 4,096-byte compact budget. Compact records are admitted at 1,048,576 UTF-8 bytes. Serialization uses a bounded in-memory
serde sink, including the separate context budget, so oversize output never grows an unbounded
output buffer.
Finite binary64 values use correctly rounded numbers; nonfinite values preserve all bits.
Common integers are exact within ±(2^53−1), and unknown numeric additions retain their exact tokens.
Absent, null, empty and invalid text remain distinct. Neutral time values validate UTC spelling
and Gregorian dates. Qt values stay in the WSJT-X module.

Reader validation accepts additions and preserves the complete event; `recognized` returns an immutable `Recognized` borrowing the preserved event. `kind()` returns
`Kind`; `fields()` returns a non-exhaustive `FieldsRef` with typed payloads for every current kind.
Text accessors use `Option<Text>` for absent, null, empty, and raw distinctions, while `Binary64`
retains negative zero and nonfinite payloads. Family additions include N1MM `previous_start` and
fldigi RX ranges. `Event` exposes family, kind token, mapping, context, wire ID, and native views
without family features. Unknown additions remain available through `Event::value()`.
A matching supplied profile's `recognize` hook runs before unknown-family fallback. Its
`ProfileView::new` result validates common fields before exposing typed accessors. Without a
matching profile, external families retain the native/uninterpreted fallback.
`NativeEvidence` is opaque and preserves unknown JSON members, including MQTT and IPFIX evidence;
class-specific owned models are deferred until those codecs ship. Producer validation rejects unknown
members recursively, including contexts, hops, fields, radio, colors, native headers, dependencies
and family-supplied structured views. Native consistency requires an explicit supported family
profile; carriage itself never verifies the original native protocol.

`qgi::Qgi` receives one UDP event or LF/CRLF-delimited TCP record. Reception appends exactly one
observer hop and preserves all prior content. Eight existing hops reject a ninth atomically.
Parser and compact-output limits are reapplied after appending. Forwarding adds no hop and uses
the reader profile for newer preserved content. TCP errors consume through the next LF. If an
oversized incomplete frame has no LF, the codec enters delimiter-discard recovery; reset clears
that framing state. EOF with an unfinished frame returns `truncated`.

## N1MM mapping and evidence

`n1mm::N1mm` implements Annex D revision 1 for all 11 exact root spellings. It implements
`Codec` and `Profile`, with datagram framing, one event or one textual unknown-type skip,
and no session state. `Skip::native_name` carries the literal qualified root name;
`native_type` retains numeric discriminators for other families. `N1mmError` is the typed source
of core errors. The XML declaration never becomes `native_version`, and contact IDs become
opaque `record_id` text, never `wire_id` or observer identity.

The six [dated source pins](../spec/annex-d-n1mm.md#d1-source-pin-and-evidence-boundaries)
cover the published appendix, example download page/XML, installation guidance, FAQ, and Windows
manual, retrieved November 12, 2026. These documents define the native layouts; Annex D states the
reader/writer policies separately. No upstream content was fetched during implementation.
The appendix recommends broadcast/lookup port 12060; the CLI defaults to `127.0.0.1:12060`.
Its listener supplies `from_application`; capture decoding supplies `unknown` direction.

The scripted N1MM peer uses those same Annex D D.4 broadcast catalogs and the D.5 UTF-8
declaration and text escaping conventions. The field-built library writer constructs inbound
commands only, so the simulator builds broadcast XML directly and validates every datagram with
the shared codec before sending it. No native layout or protocol revision is added.
Annex D D.5 pins S1's [Setting N1MM's Frequency](https://n1mmwp.hamdocs.com/appendices/external-udp-broadcasts/)
statement that the QSY input changes N1MM's frequency and its connected radio's frequency.
The simulator reflects that change in the selected radio's next scheduled `RadioInfo`, and in
later contacts and spots. S1's **Sending Spectrum Data** describes display input, so it changes
no broadcasts. Neither input has a documented acknowledgment, and the simulator sends none.
The source pin is the dated document/hash in Annex D, not an invented logger build number.
The simulated rig tunes in 10 Hz steps by dropping the requested single-Hz remainder; that
precision choice is simulator policy, not an additional upstream acceptance rule.

Contact/radio integers in 10 Hz units multiply exactly by 10. Spot, QSY, and scope decimal kHz
convert exactly to integer hertz without floating point, including 137.5 and 475.0 kHz. Sub-Hz,
out-of-range, duplicate, nested, and invalid-encoding scalars remain native-only. Radio labels,
focus/active radios, running/stereo/transmitting flags, opaque contact IDs, and received-exchange
aliases follow their individual catalog entries; nothing infers physical topology or source identity.
Score counts/points map only the unique total/ALL selectors within the unique breakdown container.

Annex D's UTC sources establish the logged time's time-zone/DST conversion. Exact calendar-valid
`YYYY-MM-DD HH:MM:SS` text maps independently to start, previous_start, or time. Every valid time
is accepted as sent, including a wrong operator clock. No clock comparison, plausibility window,
repair, inferred end, or warning is added. Invalid timestamps preserve native evidence and omit only
their mapped field. Lookup roots map only their cataloged timestamps.

The [XML decision](DEPENDENCIES.md#n1mm-xml-decision) uses an in-module bounded tokenizer with no
external resolution. Admission checks datagram size, detection/UTF-16 completeness, declaration
syntax/version/encoding, document-wide declaration isolation, document-order syntax/resources,
then root dispatch, mapping eligibility, and numeric conversion. Names use original-encoding
byte budgets; text uses UTF-8 scalar lengths and original invalid-unit lengths. Invalid units
survive only in root-contained character data/CDATA. Comments, processing instructions, namespaces,
attribute normalization, entities, and line endings follow Annex D. Bounds are 65,507 datagram/text
bytes, depth 16, 1,024 elements, 16 attributes per element/256 total, 128 lexical-name bytes,
and 128 characters per eligible interpreted numeric token.

`set_frequency` and `n1mm.spectrum` commands require only their cataloged fields and no encoding
options, native version, wire ID, or radio instance. Frequencies use integer Hz and canonical kHz.
The writer preserves positive scale text, derives DataCount, preserves level order, escapes XML
text in one pass, uses paired tags and the exact UTF-8 declaration, and admits the complete result
before returning bytes. No acknowledgment is synthesized.

Observed re-encoding verifies recognized fields against native evidence and returns exact original
bytes. The optional view contains only `root` and BOM-excluded, otherwise unprocessed `xml`, with
matching invalid-text wrappers. Strict publication checks that entire view and rejects additions.
N1MM-only field capacities are scoped by family in the neutral JSON validator, including core-only
builds; the core imports no codec. Independent `n1mm-radio.xml` evidence plants SO2R swaps, and
process tests exercise numeric binds, malformed/unknown input, listener context, file/stdin decoding,
and oversized capture rejection. The 2026-11-15 live captures below add QSY
response evidence and answer Annex D.8 questions within the observed build;
four incomplete XML payloads remain rejected.

## Acceptance and supplemental evidence

`tests/conformance.rs` hashes every complete vector file, checks manifest metadata, executes every
instruction, and checks that the manifest and directory have identical file sets. Unknown classes
fail. The qgi manifest's annex hash is also checked. WSJT-X's source hash is compared with the pin
above. Informative views and original-byte retrieval are tested separately from normative events.

| Family | Positive | Command | Command negative | Negative | Skip | Compatibility | Embedded reencode |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| wsjtx | 165 | 67 | 69 | 80 | 5 | 14 | 81 |
| n1mm | 1105 | 21 | 56 | 65 | 4 | 9 | 1105 |
| qgi | 13 | 0 | 0 | 22 | 0 | 0 | 13 |

The manifests contain no standalone `reencode` class today; the exported runner handles it, and
all embedded re-encoding instructions execute. qgi compatibility checks are embedded in positives.
All 1,695 manifest vectors and 1,199 embedded re-encoding operations pass. Counts come from
the current manifests; the N1MM vector README lists older totals. The runner retains a negative
command containing an unpaired surrogate as raw JSON until construction rejects it; it never
replaces the offending scalar. `conformance::read_vector` exposes that instruction reader.

The old layout/schema/string/date/color/boolean/sentinel/direction fixtures and corresponding
`tests/protocol.rs` tests were retired because the independently reviewed specification vectors
supersede them. Their generator no longer maintains a second protocol oracle. The 120-message
variation corpus remains in `tests/fixtures`, with synthetic callsigns, generated by the independent
standard-library `struct` script. Its sequence, exhaustive-prefix, mode/negotiation helpers and
10,000 randomized finite-binary64 checks use the new event API. Qt primitive validation and
inconsistent-date-time/optional-tail encoder guards remain covered inside the family.

Additional planted cases cover unknown classes and changed manifest bytes, duplicate and reserved
JSON keys, precise unknown integers, null/empty/absent context, neutral value bounds, recursive
producer rejection, partial and multiple TCP frames, EOF/recovery, and typed family errors. A maximum-size invalid UTF-8 observation with its structured view
checks Annex B admission separately from Annex I rejection. The
fuzz harness accepts arbitrary binary, arbitrary event JSON and qgi datagram/stream input through
the public API on nightly-2026-10-30. A separate `n1mm` target checks arbitrary XML and field-built
commands with exact observed round trips and strict publication. Both targets are seeded from the
independent vectors and run for 60 seconds each in `cargo xtask verify`. Live-peer interoperability remains separate evidence.

## Simulator timing and reactions

The simulator's timing evidence comes from released WSJT-X `v3.0.2`, commit
`ccdfaf3c1c109010d15399674ce278167cfde848`, the Annex B pin above. The source was fetched
read-only from the WSJTX GitHub repository; playback itself needs no network fetch. The Python
0.3.1 ALL.TXT reader supplies parsing compatibility evidence, and Desktop's independently
captured Python 0.2.0 datagrams supply the output oracle after callsign substitution.
See [simulator validation](simulator-validation.md) for normalization and planted failures.

All periods below are T/R periods, not the duration of the encoded waveform. Source links
refer to `widgets/mainwindow.cpp` at that exact released commit.

| Mode or recorded label | Established period | ALL.TXT playback and released source |
| --- | --- | --- |
| FT8, FT8_SH, FT8_SF | 15 s | Play ordinary received decodes; SuperFox Tx lines remain skipped. [Period, line 11007](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11007). |
| FT4 | 7.5 s | Play. [Line 10914](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L10914). |
| JT4 | 60 s | Play. [Line 11156](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11156). |
| JT65 | 60 s | Play. [Line 11301](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11301). |
| JT9 | 60 s; fast mode: 5, 10, 15, or 30 s | Skip: the recorded `JT9` name does not distinguish fast mode or its setting. [Lines 11245–11260](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11245). |
| MSK144 | 5, 10, 15, or 30 s | Skip: the selected setting is absent from the log. [Lines 11441–11478](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11441). |
| Q65 | 15, 30, 60, 120, or 300 s | Play only a period-bearing label such as `Q65-60C`; skip bare `Q65`. [Period choices, line 11381](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11381), [label construction, lines 13135–13147](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L13135), and [log writer, lines 15221–15239](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L15221). |
| FST4 | 15, 30, 60, 120, 300, 900, or 1800 s | Skip: the selected setting is absent from the log. [Lines 10854–10856](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L10854). |
| FST4W | 120, 300, 900, or 1800 s | Skip: the selected setting is absent from the log. [Choices, line 566](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L566), [setting handler, lines 13121–13124](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L13121). |
| WSPR | 120 s | Known period, but a separate log and WSPRDecode layout; skip as not an ordinary Decode. [Period, line 11541](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11541), [WSPRDecode, lines 13419–13429](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L13419), [log destination, line 15272](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L15272). |
| Echo | 3 s internal period | Known period, but measurements use a separate layout and `all_echo.txt`; skip as not an ordinary Decode. Automatic measurements are aligned to 6 s. [Period, line 11585](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11585), [measurement formatting, lines 2440–2457](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L2440), [log destination, lines 15273–15275](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L15273). |
| FreqCal | 5, 10, 15, or 30 s | Skip: the selected setting is absent from the log. [Lines 11628–11639](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L11628). |

The [released log writer](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L15211)
records timestamp, dial frequency, Rx/Tx, mode label, and decode text. Only Q65's label embeds
the selected period; timestamp gaps, DT, and defaults do not establish a missing setting.
Q65 label validation follows the released [submode bounds](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L13076):
15 s allows A–C, 30 s A–D, 60 s A–E, 120 s A–F, and 300 s A–E. The label supplies Status
mode `Q65`, its submode letter, and integer period; Decode uses the native `:` marker.
The writer also records [FT8_SH/FT8_SF labels](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/widgets/mainwindow.cpp#L15242)
while the active mode remains FT8. These labels retain the 15 s period, Status mode `FT8`,
and Decode marker `~`; FT8_SF is written only for Tx, which remains skipped.
FT4 uses the header's not-applicable integer T/R period sentinel because 7.5 seconds is not
representable as u32 seconds. Other playable modes retain concrete integer periods.

Unknown names and modes without a recorded selectable period are counted and skipped before
cycle grouping. The summary lists their distinct names in sorted order, escaping non-ASCII and
control characters for terminal output. Received lines before `--from` do not enter the skip
count. If nothing playable remains, the error retains `no received decodes` and appends the
skip summary when modes were skipped. WSPR captures can be played using native NDJSON playback
without converting WSPRDecode into Decode.

All header links below use the exact pin in Annex B:

| Reaction | Header evidence |
| --- | --- |
| Replay: stored Decodes in order, New false, then Status | [lines 329–341](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L329) |
| Status on supported state changes, including decoding start/end and changed Rx offset, DX fields, mode, or transmitted message | [lines 166–189](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L166) |
| Halt Tx: disable Auto Tx, or halt immediately; changed state uses Status | [lines 344–350](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L344) |
| Free Text: stage/clear text, or select staged text unchanged; no standalone acknowledgment | [lines 353–381](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L353) |
| Configure: supported settings, empty/no-change sentinels, silently ignored invalid values; changed state uses Status | [lines 488–508](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L488) |
| Clear: erase selected windows; no acknowledgment | [lines 235–253](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L235) |
| Close: request graceful shutdown, send Close before exit | [lines 321–326](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L321) |
| Location: change session locator | [lines 411–425](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L411) |
| Heartbeat: exchange supported schema | [lines 109–138](https://github.com/WSJTX/wsjtx/blob/ccdfaf3c1c109010d15399674ce278167cfde848/Network/NetworkMessage.hpp#L109) |

The simulator's receive-only state doesn't claim transmission or rig-frequency-table effects.
It implements the state it can observe and emits no invented success response. Reply, highlighting,
annotation and unavailable named configurations have no synthetic acknowledgment. Shutdown Clear
then Close matches the Python retirement contract. UDP capture playback emits the captured
messages unchanged; qgi playback forwards complete events and adds no hop at send time.

## fldigi mapping and evidence

The codec follows [Annex E](../spec/annex-e-fldigi.md), pinned to the released
[fldigi 4.2.13 archive](https://www.w1hkj.org/files/fldigi/fldigi-4.2.13.tar.gz),
SHA-256 `a1e8d990359ce9c0cce3ceb5116fd0cf72c95528969766898640ca6ca2dba8d4`.
Annex E records the archive-member hashes and the complete handler audit. No source
was retrieved for this implementation. Independent synthetic RF evidence is in
`tests/fixtures/fldigi-frequency-response.xml`; the unchanged specification suite
provides 650 cases and 455 exact re-encoding checks. These are profile tests, not
captures from a live fldigi instance. The separate 2026-11-14 live evidence below
now checks all received responses from that build.

The shared XML tokenizer in `src/xml.rs` retains Annex D's encoding, namespaces,
DTD isolation, line-ending/entity handling, invalid-unit preservation, document-order
resource checks, and attribute/depth/name limits. N1MM supplies its original limits.
fldigi supplies a 262,144-byte input/text budget and 8,192 elements. Its additional
XML-RPC layer checks the entire container grammar before container counts, numeric
lengths, scalar conversion, method/association, context, dispatch, and output size.
An unfinished declaration is malformed under Annex E; other unfinished XML is truncated.
Arrays, structs, faults, nil and unknown types need no new XML dependency.

`Fldigi` implements the public `Codec` and `Profile` traits without association state.
Construct per-call metadata with `RequestAssociation::for_method` or
`RequestAssociation::from_request_body`, then pass it to `DecodeOptions::with_metadata`.
`text.get_rx` responses need the request's two integer arguments. Context and correlation remain
caller-owned; structured evidence never supplies association. A compatible but wrong
caller method cannot be detected from a response that does not name its method.
Faults always produce error results; unmatched valid values and unassociated responses
remain native. Unknown roots/types have unavailable verification. The evidence view
contains only root, whole original XML text, and the method when known.

RF double values map only when exactly integral within the common integer range.
Setter responses carry the old RF value. Audio carrier is RX offset only. No QSO,
station identity, sideband arithmetic, session version, cursor, or completed character
is inferred. RX chunks preserve their entire byte sequence, including split UTF-8.

`Codec::encode_commands` returns separate, ordered bodies. Shared `send_text` appends
text then requests TX only when transmit is true; optional-offset `set_frequency`
sets RF then audio. The single-body `encode_command` rejects multi-request operations.
A caller must wait for the preceding response's matching success type before sending
the next request, stopping on a fault, wrong type, transport error, or lost association.
In particular, bundled empty-string replies are native, not nil acknowledgments, and
cannot advance text transmission. Encoding opens no connections and changes no RF state.

`Profile::verify` and `Codec::reencode` accept per-call `VerifyOptions`.
`Event::recognized_with` and `PublicationOptions::with_verification` use the same association.
Re-encoding compares recognized content and any supplied evidence view; it never adds
an absent view. Unknown or unassociated content can be retrieved unchanged with
unavailable verification, which is not a verified mapped interpretation. Output admission
uses actual compact JSON size, including the view and caller contexts, at 1,048,576 bytes.

The CLI's HTTP transport sits outside the codec. It polls eight mapped state getters
and `rx.get_data`, creates distinct request correlation IDs, and prints associated
responses with direction `from_application`. It supports bounded Content-Length,
chunked, and close-delimited replies, without redirects, compression, proxies, DNS,
or retries. HTTP status does not change XML-RPC body interpretation. The adapter
checks numeric loopback before connection and applies a five-second total deadline.
See [the fldigi guide](user/fldigi.md) and [security rules](../SECURITY.md).

The default XML-RPC port is documented in the same archive's `doc/fldigi.1.txt`
(`--xmlrpc-server-port`, default 7362) and `src/include/data_io.h`
(`DEFAULT_XMLRPC_IP_PORT`). The complete local files hash to:

```text
39c9cfd99077a86c7b91b5d09f25ed2ce9332573be2cec14e67a74808d9de3b9  doc/fldigi.1.txt
9e2e0efd5d315527d58361c7621154b1caf299df0cebc20c0c6923c3d108d5ef  src/include/data_io.h
```

## fldigi simulator

`sim --fldigi` is a caller-side stand-in for the 50 mapped methods in
[Annex E.4](../spec/annex-e-fldigi.md#e4-complete-mapping-catalog). It uses Annex E's
canonical XML-RPC response envelope and scalar forms. The library only constructs
requests, so the simulator builds response bodies directly. The independent Annex E
catalog drives a test of every response type, including a planted string where a
frequency double is required. The shipped poller and fields-built commands also run
against the shipped server in serialized loopback tests.

The source is the same pinned [fldigi 4.2.13 release archive](https://www.w1hkj.org/files/fldigi/fldigi-4.2.13.tar.gz)
as Annex E, retrieved on 2026-11-12. Archive
member paths below identify files inside that exact archive; their hashes cover the
complete files. S2, S3, S6, S12, S13, and S17 retain Annex E's identifiers and hashes.

| Reaction | Released source / derivation |
|---|---|
| RF and carrier setters return old values; modem selection returns the old name or `No such modem` | S2 `Rig_set_frequency`, `Main_set_freq`, `Modem_set_carrier`, `Modem_set_by_name`. RF zero keeps the current value; positive fractional RF is truncated. The simulator refuses values outside its safe unsigned integer range. |
| Modem names, ADIF mode, and ADIF submode are separate | S2 `Modem_get_name`, `Modem_get_mode`, `Modem_get_submode`; all 169 S13 mode-table name/export tuples are represented. |
| TX, RX, abort, and tune change state; tune has uppercase `TX` state and lowercase `tune` status | S2 `Main_tx`, `Main_rx`, `Main_abort`, `Main_tune`, `Main_get_trx_state`, `Main_get_trx_status`. S6 `abort_tx` stops the engine or tune. |
| Empty logbook reads return `NONE` for the last record and the released ADIF header for all records; band follows RF | S2 `Logbook_last_record`, `Logbook_all_records`, `Log_get_band`; `src/logbook/logsupport.cxx` `last_adif_record` / `all_adif_records`; S13 `band` / `band_name`. The empty all-records output includes both released `<EOH>` markers. |
| Appending text does not start TX | S2 `Text_add_tx` calls `FTextTX::add_text`; `Main_tx` separately requests the TX button. Text consumption, elapsed time, and automatic RX on queue completion are simulator policy. An empty `main.tx` sends no bytes and waits for text or a stop command. |
| Nominal-nil methods return an empty string, observed as `native` | S2's `value_nil` aliases default `XmlRpcValue`; S12 `executeMethod` normalizes invalid results to an empty string; S3 `stringToXml` emits `<value></value>`. See Annex E.1.2. No mapped nil acknowledgment is invented. |
| Unknown/unmapped method: HTTP 200, faultCode `-1`, faultString `<method>: unknown method name` | S12 `executeRequest`, `generateFaultResponse`, `generateHeader`; `XmlRpcServer.h` defaults the fault code to `-1`. Even methods registered by fldigi but outside the mapped stand-in receive this fault. |
| Missing or unfinished methodName: HTTP 200 with the same fault for the empty method name | S12 `parseRequest` returns an empty method string when S17 `parseTag` fails. It doesn't use the standard XML-RPC `-32600`/`-32700` errors. A recognizable methodName can dispatch even when the surrounding XML is incomplete; argument-free handlers ignore parameters. |
| Wrong scalar argument type: fault `-1`, `type error`; missing argument array: `type error: expected an array` | S3 `assertType`/`assertArray`, S2 bundled `paramList`, and `XmlRpcException.h`'s default code. The stand-in bounds scalar parsing and argument count; it doesn't reproduce undefined numeric conversions or every permissive malformed spelling. The five named entities decode once; numeric references remain literal, as in S17. |
| Missing/invalid Content-Length or EOF before a complete header/body: close without XML-RPC response | `XmlRpcServerConnection.cpp` `readHeader`/`readRequest`. The stand-in additionally rejects duplicate framing, transfer encoding, unsupported content encoding, and resource-limit violations. |
| RX length/ranges use byte offsets; range reads do not drain the widget | S2 `Text_get_rx_length`, `Text_get_rx`, `Text_clear_rx`; S4 `length`/`text_range`. Bundled `paramList::getInt` clamps start and length. `(0,-1)` returns all available bytes; the stand-in returns only defined available bytes for nonzero starts with length `-1`, and an empty range for an empty widget. |
| Raw RX reads drain a separate buffer; widget clear leaves raw RX intact | S2 `RX_get_data`, `Text_clear_rx`; S6 `get_rx_data` and `add_rx_char`. The raw buffer resets before adding a byte after 4,096 bytes, matching `RAW_BUFF_LEN`. |

Additional complete archive-member hashes:

```text
b0e5604ea32f6fa670facd07a44fa52d1ccee14e7e51ba53550222742a21f56c  src/xmlrpcpp/XmlRpcServerConnection.cpp
3e9d2eec5b622272cf95c2ac060846d8a8abdedeceb01badc4435f3c1381e6c7  src/xmlrpcpp/XmlRpcException.h
71d817e38cf8a7ffa6d8c0f254b60c7ef84e5a977db02731c5df17642aaf8df7  src/logbook/logsupport.cxx
```

Logbook reads represent an empty synthetic logbook. Other read-only log fields use
fixed synthetic defaults (2026-01-01, 0000, reports 599, empty descriptive fields).
The script and initial contact call/locator use `--call` and `--grid`; those options
do not add station identity to codec fields. The seed chooses a synthetic Q-prefixed
peer. The finite RX script pauses during TX/tune. Changing contact getters does not
rewrite already scripted text.

Approximate throughput in bytes per simulated second is BPSK/QPSK31 3.125,
BPSK/QPSK63 6.25, BPSK/QPSK125 12.5, BPSK250 25, RTTY 6, CW 2,
MFSK16 3.9, MFSK32 7.8, and 3 for the remaining modes. `--speed` scales these
rates. These are text pacing choices, not source-derived DSP timings or macro
execution. Tests advance a logical clock to check exact consumption and planted
empty-queue failures without sleeping. Stop commands preserve the unsent widget
text; `text.clear_tx` removes it.

The audited TCP adapter takes numeric `SocketAddr` values, rejects non-loopback
and zero-port binds before opening a listener, and checks accepted peers. The server
uses one nonblocking event loop, at most 16 active streams, five seconds per exchange
(including idle keep-alive), 16,384 header bytes, and 262,144 body bytes. Headers require
positive Content-Length. Responses use HTTP 200, explicit length, and XML-RPC bodies;
sequential keep-alive is supported. RX and TX text buffers have 65,536-byte caps so
base64 replies fit the codec's observation budget. A full TX queue or oversized
response produces a simulator-limit fault. No socket or process capability enters
the library. Policy tests mutate the listener bind, loopback guards, DNS spelling,
nonblocking setting, and deadline; each mutation fails the audited token check.

## WSJT-X 3.3 and JTTY evidence

Types 17–19 are pinned to the published pre-release `v3.3.0-beta16`, commit
`9b9a4052e3373723f7ddf638a568510069103fab`, tarball SHA-256
`5d562341bc3d0ccc2a06e56ed67e7e3f95b588facc0d9dd86a09e1a8ecf8a1c6`, which matches the release's own
`SHA256SUMS`. The `v3.0.2` tarball SHA-256 is
`8483a851bcb6455f5787de87b89efdf90e928842debde036e287e93e7f3837bd`.
[Annex B.9](../spec/annex-b-wsjtx.md#b9-revisions-2-and-3-wsjt-x-33) records the acceptance, source
hashes and line evidence. Code takes precedence over header commentary. No source retrieval occurs in
generation or verification.

The published pre-release itself was run on 2027-01-01: every datagram in `wsjtx-3.3.0-beta16-jtty-udp.ndjson`
decodes and re-encodes to the same bytes, and its JTTY text matches what was transmitted.

The `wsjtx-jtty19.json` fixture retains all 22 type 19 datagrams from installed Windows and macOS
builds of the change that became [WSJT-X pull request #171](https://github.com/WSJTX/wsjtx/pull/171),
including original capture hashes and line numbers. Its wire bytes are copied,
not re-encoded. The generator consumes these independent oracles to build
conformance vectors; schema 3, UTF-8, full i64 IDs, null/empty/raw text, a missing start, truncations
and trailing extensions also have constructed cases.

To replay recorder NDJSON, convert each original `data_b64` datagram using
`qg-interop decode --wsjtx`, retain its `native.data`, and attach the recorder's
`received_at` truncated to millisecond precision. Run
`qg-interop sim --capture converted.ndjson --to 127.0.0.1:12237 --speed 100`
against `qg-interop listen --wsjtx 127.0.0.1:12237 --human` (or `--json`).
Recorder envelopes and QGI event envelopes are distinct formats.

## PSK Reporter IPFIX source evidence

[Annex H](../spec/annex-h-pskreporter-ipfix.md#h0-source-pins-and-authority) pins the local
RFC 7011, developer page, WSJT-X v3.0.2 and v3.3.0-beta6, and fldigi 4.2.13 sources,
retrieved 2026-11-14T17:28:27Z with their SHA-256 hashes and field/template line evidence.
The page's RFC 5101 wording and software spellings resolve to RFC 7011 and PEN 30351 IE 8.
The program profiles preserve fldigi's zero options scope as a diagnosed legacy exception,
five-byte versus four-byte frequency, fixed persistent identifier, source flags, and padding.
Live captures confirm both WSJT-X versions and fldigi 4.2.13's long receiver profile
without codec changes; Annex H.5–H.6 records the observed fields and sender behavior.

Independent synthetic program submissions are in
`crates/qso-graph-interop/tests/fixtures/pskreporter-ipfix.json`, generated by the
standard-library packers in `scripts/gen_ipfix_vectors.py`. The generator also produces
`spec/vectors/pskreporter-ipfix`; Rust executes all its entries, including truncation,
variable-length, padding, cache-overflow and exact-profile oracles. Stateful tests plant
session/domain collisions, replacements, withdrawals, reset/expiry, missing or ambiguous
receiver dependencies, and evidence mutations. The `ipfix` fuzz target exercises message
and seeded template state, two exporters, message sequences, and record verification.
No source documents were copied and no service connection was made.

## PSK Reporter MQTT captures

[Annex G](../spec/annex-g-pskreporter-mqtt.md) revision 1 pins the supplied service
page (`www.mqtt.pskreporter.info_index.html`, retrieved 2026-11-14T17:28:27Z,
SHA-256 `d5fd2ea058681ff5f4777d3e7383802e0fa8964ce9b7ad0acdced4c3eb47248d`)
and anonymized 2026-11-14 capture (`mqtt-capture-q.json`, SHA-256
`221c57920393bd85a2e8386e28f952f7427db0939f76e7a7fcac504eebb1e09f`).
No service was contacted. Page lines 1232 and 1329–1341 establish spot topic and
payload meanings. The page links receiver-information documentation at 1063 but
does not define its fields: those remain native, with observed types checked.
The corrected fixture preserves all 460 anonymized records and yields 400 spots
and 60 receiver-information events without errors. The topic replaces each
callsign `/` with `.` in all records; 41 spots and one rxinfo record contain slash
calls. This rule is observed in the capture and reported for all 460 original
records by the caller; the service page does not document it. Literal payload
callsign periods are absent from the capture and rejected as ambiguous by QGI
policy. Independent literal field oracles cover all 42 slash-bearing records;
generators never import the Rust implementation.


## Live peer captures (2026-11-14/15)

The lab Windows 11 VM ran the real programs below. The recorder produced one
NDJSON object per receive (`received_at`, transport, numeric local/peer addresses,
`data_b64`); the QSY file records sent commands (`sent_at`, transport, peer, case,
`data_b64`). The fldigi file records method and base64 **whole HTTP** requests and
responses, with `timed_out` on the empty timeout. Tests remove HTTP framing only
at the codec boundary; no HTTP/XML/datagram bytes are rewritten in storage.
All supplied recorder NDJSON files are copied exactly to
`crates/qso-graph-interop/tests/fixtures/live-captures/`. Original wire/recorder
artifacts retain their original formats without added license/header bytes;
SHA256SUMS pins each capture and the LF-normalized fldigi transmitter text log.
The log's text is otherwise unchanged, without an added header. New test code and the independent field oracles
carry SPDX identifiers.

| File | Program and production method | Date (UTC) | SHA-256 of stored artifact |
|---|---|---|---|
| `n1mm-1.0.11480-udp.ndjson` | N1MM Logger+ 1.0.11480; contacts logged/edited/deleted through its GUI; UDP broadcasts to 127.0.0.1:12060; AppInfo on log open | 2026-11-15 | `68d1aa0e421d4ef765dd4c3343a141bb83b70568ddf5445a67ee56b1c72d67c1` |
| `n1mm-1.0.11480-qsy-sent.ndjson` | Recorder's nine radio_setfrequency commands sent to N1MM at 127.0.0.1:13064; RadioInfo reactions in UDP file matched by timestamps | 2026-11-15 | `ee3b4af58371c70c27c74d4e0c46c6220753be62a633d6906869ad0c6e64d2c6` |
| `n1mm-1.0.11480-rotor.ndjson` | N1MM Logger+ 1.0.11480; recorder on 127.0.0.1:12040 (the rotor program's port, rotor program closed) and 127.0.0.1:12060 while Alt+J turned the rotor toward the Entry window call; one `N1MMRotor` command among 18 broadcasts | 2026-11-15 | `4bf51b76e3effc71f7f1a207c515479e54349b27536956e1793f06a6b234bd1a` |
| `fldigi-4.2.13-xmlrpc.ndjson` | fldigi 4.2.13 XML-RPC reads/writes, unknown-method fault, and slow get_char_rates rerun | 2026-11-14 | `3ec87b797d5617d420add8d652e681820f4ef788bc9bf684befe2475e99d397c` |
| `wsjtx-3.3.0-pr-ft8-live-udp.ndjson` | WSJT-X 3.3.0 PR build (beta6 + type 19 as proposed), own --live-audio-test with four ft8sim signals; own validation passed 4/4 | 2026-11-15 | `64db5ea621abfd57480971f0cfe1d207964364189dae0e4db519cf7bd3e66209` |
| `wsjtx-beta6.ndjson` | Earlier installed WSJT-X 3.3.0-beta6 session; Heartbeat/Status traffic | 2026-11-14 | `7dc562b0850dd269743cb67b5d2cf2eb0052665f7668e3cd2b1cae8b2a985e27` |
| `wsjtx-3.3.0-beta16-jtty-udp.ndjson` | Published WSJT-X 3.3.0-beta16 x86_64 `.deb` in a container, its own `--jtty-live-audio-test` with one synthetic JTTY transmission from that release's `wsjt-codec`; own validation passed; 43 datagrams, 14 of them JTTYText (seven live, seven from the WAV recording) | 2027-01-01 | `59930bb2dfd924b4c7879252dc0c8e15e565c334c53dd75e4590fa9bffe7ab64` |
| `wsjtx-3.0.2-ft8-ipfix-udp.ndjson` | WSJT-X 3.0.2 general release, normal operation, live ft8sim audio through a virtual audio cable; PSK Reporter spotting enabled | 2026-11-15 | `85c4b52b94d209b313b25693dee885cf06ecb7c12e5bc10f06cb46b56cd07fcd` |
| `wsjtx-3.3.0-beta6-ft8-ipfix-udp.ndjson` | WSJT-X 3.3.0-beta6, same normal live audio and spotting setup | 2026-11-15 | `b294b23ea3ecd3f0f05bd4d889b909e2062f4b0c52f0213d3e0cfb6df61f4a93` |
| `fldigi-4.2.13-ipfix.ndjson` | Windows ham station, receiving fldigi 4.2.13 decoding transmitting fldigi 4.2.13 through a virtual audio cable; BPSK31, dial 14,070,000 Hz, audio 1,500 Hz; Spot enabled; one 256-byte UDP submission to 127.0.0.1:4739 | 2026-11-15 | `86d3d6784a247a55a939a538ff4e3af5cb2abd27f7f9d270408c214c5ff0a6ae` |
| `fldigi-4.2.13-ipfix-tx.txt` | Supplied `fldigi-4.2.13-ipfix-tx.log`, CRLF converted to LF only; setup, six timed CQ lines and verbatim receiver text | 2026-11-15 | `a948c56896b5161bbc4dbd8b42ef7ab4f196e96e48311181f4c2165dedff8753` |

`tests/live_captures.rs` checks the original file hashes (with planted byte
mutations), every datagram or XML body, exact observed re-encoding, and independent
selected field oracles. The earlier two WSJT-X files contain 20 and 40 datagrams; FT8
records 13–16 assert full decoded message, SNR, time, audio offset, delta time,
mode marker `~`, new/low-confidence/off-air flags. The PR build's Heartbeat still
reports `3.3.0-beta6` (records 1,11); its build label is caller provenance, not a
wire-derived stable-release or mapping claim. Status has empty station call/grid;
no station call is inferred from lab metadata. Existing Windows/macOS JTTYText
fixtures retain their separate source pins and evidence.

The two IPFIX captures used normal operation, not WSJT-X's audio test mode.
On the VM, `report.pskreporter.info` resolved to 127.0.0.1, so submissions went
to the recorder at UDP 127.0.0.1:4739. WSJT-X's UDP server destination was
127.0.0.1:2238 because another listener held 2237. These are capture provenance;
verification performs no DNS lookup or service connection.

The 3.0.2 capture has 209 records: two IPFIX submissions (260 and 176 bytes),
40 Decode, 142 Status, 24 Heartbeat, and one Close. The beta6 capture has 215:
two IPFIX submissions (272 and 188 bytes), 40 Decode, 149 Status, 24 Heartbeat,
and no Close. All 424 datagrams decode without errors or skips. Each first
submission yields receiver information and three spots; each second yields
receiver information only, repeating both templates and receiver data exactly.
[Annex H.5](../spec/annex-h-pskreporter-ipfix.md#h5-live-wsjtx-confirmation-2026-11-15)
records the decoded fields, reception times, export intervals, and ending evidence.
The beta6 recording ends in Status traffic, without evidence of orderly shutdown;
the absence of Close does not establish whether one was sent outside the recording
or lost. It is not evidence of a beta6 protocol change.

`ipfix-oracles.json` was independently unpacked from big-endian recorder bytes,
without using the Rust codec. It pins headers, Set IDs/lengths, receiver fields,
all six sender records, and the matching Decode/Status line numbers. Tests compare
sender call, locator, SNR, mode, dial-plus-audio frequency, and reception time
against those messages, including raw flowStartSeconds. They check both template
layouts, scope count, same-session refresh and fresh-session decoding of the second
submission, byte-exact WSJT-X submission encoding, evidence verification, planted
field drift, truncation, and missing templates. The existing codec handles these
captures unchanged.

The fldigi IPFIX file contains one submission, received at 02:55:15.884Z from
127.0.0.1:50422. `fldigi-ipfix-oracle.json` independently pins the header, exact
templates, receiver fields, and all three sender records from big-endian recorder
bytes. Receiver locator is DN13la, antenna is `Dipole`, decoder software is
`fldigi-4.2.13/windows32-ix86`, and persistentIdentifier is eight bytes
`48 22 7b 4c 69 74 69 68`. Tests check the literal authorized station and sender
calls within that fixture. All four records decode with zero errors or skips,
verify, and encode to their exact record bytes; `encode_submission` with the fldigi
profile reproduces the entire 256-byte datagram, including all padding. Sender
template 0x022c and long receiver 0x0219 match Annex H; short receiver 0x0218 is
covered by the source-derived fixture and is absent from this live packet.

The spots carry `PSK31`, informationSource 1, explicitly empty sender locators,
and literal frequency **0 Hz**, preserved without substituting the configured
dial plus audio offset. Their flowStartSeconds represent 02:50:46Z, 02:51:46Z,
and 02:52:46Z, each seven seconds after its call's first transmitted CQ line.
The six-line receiver text contains each call twice, while the packet reports
each once. The final transmitted line follows this sole submission.
[Annex H.6](../spec/annex-h-pskreporter-ipfix.md#h6-live-fldigi-confirmation-2026-11-15)
records the zero-frequency source behavior, startup prerequisites, Spot gating,
printable delimiter, 300-second queue timer, and 1800-second call/band suppression
as sender behavior, separate from protocol requirements. Planted field drift,
truncation, and missing-template checks protect the conformance assertions.
The existing codec handles the capture unchanged; live fldigi IPFIX evidence is
done under QGI-RI-0063. Verification uses only stored bytes and opens no capture
or service sockets.

FT8 cannot pack a Q-prefixed invented call as a standard callsign message: it
becomes 13-character free text and does not produce the intended spot. The owner
authorized exactly five of his current/former calls, checked not reissued, for
live-capture fixtures. Their exact names and rationale are in the policy check;
no suffix or other real-format call is excepted. Tests plant an unrelated call
inside base64 NDJSON and move an allowed call outside the fixture directory to
prove both restrictions. This exception does not authorize invented non-Q QSOs.
The callsign scan inserts field separators for the exact S5 sender template,
preserving every byte: a call followed immediately by a timestamp byte `0x6a`
must not become a fictitious call suffix. It checks variable field content and
trailing bytes, and falls back to the raw scan for unrecognized or incomplete
framing. Planted calls, suffixes, mode text, and malformed inputs protect these
boundaries. Lowercase `.txt` evidence follows the same fixture-only allowlist.

The N1MM file contains 130 records (61 RadioInfo, 51 score, 10 spot, 5 contact,
1 edit, 1 delete, 1 AppInfo). **126 decode successfully; records 19,33,38,51 are
incomplete XML and correctly fail as truncated.** Those bytes are preserved and
never repaired or partially mapped. Thus zero decode errors across the supplied
N1MM file cannot be claimed. UTF-8 names/comments in the incomplete records are
raw-byte evidence only. Q2XYZ/P's mangled name originated in the lab automation;
it is not evidence of an N1MM encoding conversion. The GUI stored Japanese as
`???`. [Annex D.8.1](../spec/annex-d-n1mm.md#d81-answers-from-n1mm-logger-1011480-2026-11-15)
answers all 17 numbered questions and identifies the remaining limits.

The fldigi file contains 61 records: all 61 request XML bodies and 60 received
response XML bodies decode successfully. Record 19 has no response bytes after a
10-second timeout; no XML message is fabricated. Record 59's rerun returned
3,237 HTTP bytes in approximately 19 seconds (3,150-byte XML body). Record 58 is
an ordinary HTTP 200 XML-RPC fault with code -1, not a codec failure.
[Annex E.8.1](../spec/annex-e-fldigi.md#e81-fldigi-4213-on-lab-windows-11-2026-11-14)
records the fault shape, timings, and observed 0.0.0.0 server bind.

No codec behavior changed: all complete traffic confirms the existing mappings,
including N1MM frequency scaling and fldigi lexical fault codes. No mapping
revision is required to document these observations. Tests run offline through
the public family codec API and never start or contact these peers.
