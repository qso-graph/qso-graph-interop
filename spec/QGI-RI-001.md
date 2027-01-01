<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# QGI-RI-001: the QG Interop reference implementation and its proofs

**Status: draft, 2026-11-15;** issue #5's review items are dispositioned in §9.
The reference implementation of `QGI-SPEC-001`, in Rust, and the deliveries that prove it: the
`qg-interop` CLI, its simulator, the C ABI, and applications that use the library, QSO Graph Desktop
first. Evidence is this repository at `de34f6b` (0.1.0) unless a row names a later release.

**QG Interop is its own product, released on its own schedule.** Applications that use it depend on
its releases; no application's release is a condition of an Interop release.

**Delivery order:** WSJT-X, then N1MM Logger+, then fldigi,
followed by PSK Reporter MQTT and IPFIX, and `qgi` event carriage: six official families. The first
release needs the first three (`QGI-RI-0049`); the others join it as they are ready, and all of them
gate 1.0 (`QGI-RI-0048`). “Peer” has the meaning defined in `QGI-GEN-0002`.

**Status column:** `Met` is true at `de34f6b`, with the evidence named; `Target` is required and not yet
true, and is a finding until it is `Met`. Verify methods as `QGI-SPEC-001`, plus `Static` (checked
without running) and `Demo` (observable by running).

## 1. Principles

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0001` | **The implementation follows the specification, never the reverse.** Where they disagree, the implementation has a defect or the specification changes first, by its own revision. | Inspection | Met for WSJT-X, N1MM, fldigi, and qgi (2,345 unchanged specification vectors) |
| `QGI-RI-0002` | **Every delivery, ours or another team's, uses the library's public API.** No application has a private path; when one needs something the library lacks, the library gains it for everyone. | Inspection | Target (Desktop decodes WSJT-X itself, `qso-graph-desktop/extensions/wsjtx`) |
| `QGI-RI-0003` | **Rust's own patterns, not new ones:** serde's split of a stable core and formats, sans-I/O codecs, `#[non_exhaustive]`, the Rust API Guidelines. A novel mechanism needs a written reason. | Inspection | Met (public Codec/Profile, sans-I/O, serde, non-exhaustive types; bounded JSON rationale in docs/PROTOCOL.md) |
| `QGI-RI-0004` | **The library holds protocol, applications hold policy** (`QGI-GEN-0004`). | Inspection | Met (`lib.rs`: "Callers own sockets, destinations and control policy") |

## 2. Packages

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0010` | **The library's core** (the event model, the family trait, the error type and the conformance kit) **depends on no family module**; transport helpers sit outside it so the core stays free of I/O. There is no separate `-core` crate: a third party uses `qso-graph-interop` with `default-features = false`. | Static | Met (core imports no family; core-only build and tests) |
| `QGI-RI-0011` | **The six official families** may ship as feature-gated modules of one crate, using only the core's public API; a family moves to its own crate when its release pace needs it. | Static | Partly Met: four feature-gated families (wsjtx, n1mm, fldigi, qgi; remaining three families Target) |
| `QGI-RI-0012` | **Features:** one per family, `serde`, `conformance`. The library has no transport features: codecs do no I/O (`QGI-SEC-0005`) and transport is the CLI's (`QGI-RI-0030`). Defaults decided before 1.0. | Test | Met at 0.2.0-beta.1 (default wsjtx/n1mm/fldigi/pskreporter-ipfix/pskreporter-mqtt/qgi/serde; conformance optional); the default set stays open under D5 |
| `QGI-RI-0013` | **Crate names chosen before the first crates.io publish** (permanent), fitting the specification's scope, which is no longer UDP alone. | Inspection | Met (D1) |
| `QGI-RI-0014` | **A separate `-ffi` crate** for the C ABI; the CLI is its own crate. | Static | Met (separate CLI and cdylib/staticlib FFI crates) |
| `QGI-RI-0015` | **The `-ffi` crate generates its C header with cbindgen;** the build and CI verify the generated header matches the ABI code so the two cannot drift. | Static, Test | Met (cbindgen 0.29.4; xtask header comparison, planted drift, CI) |

## 3. Library

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0020` | **The event model in Rust uses neutral core types** for time, frequency, text and identifiers (`QGI-MOD-0006`); a family's wire types stay in its native message. | Static | Met (neutral integer, instant, time of day, text and binary64; Qt types confined to wsjtx) |
| `QGI-RI-0021` | **Every public enum and growable struct is `#[non_exhaustive]`.** | Static | Met (public enums and growable structs are non-exhaustive) |
| `QGI-RI-0022` | **A family is a type implementing an open public trait**: decode to an outcome (zero or more events and skip notices, or one atomic error), encode commands from fields where the family sends, separately re-encode observations from native evidence, and declare framing and limits (datagram, stream, request/reply, publish/subscribe or templated records). Stream families decode from a caller-owned buffer, as `tokio-util`'s `Decoder` does, without depending on an async runtime. Another crate can implement it without forking. | Test | Met for fldigi request/response as well (Open Codec/Profile, ordered encode_commands, caller-supplied verify_with/reencode_with association) |
| `QGI-RI-0023` | **Codecs meet `QGI-SEC-0005`** (the specification owns the no-I/O rule). | Static, Test | Met for all four implemented families (Sans-I/O library; token policy retains its socket/process ban) |
| `QGI-RI-0024` | **Family errors are their own types, wrapped by a `#[non_exhaustive]` core error; `Display` is a message, not a debug dump.** The core error is open: it carries any family's error as its `source()`, recovered with `downcast_ref`, and names no family type itself (`QGI-RI-0010`). | Test | Met after 0.2.0-beta.1 for all six families (`wsjtx::Error`, `N1mmError`, `FldigiError`, `IpfixError`, `MqttError`, `qgi::Error`, now public), at every `Codec`/`Profile` boundary and `encode_submission`; `tests/family_errors.rs` checks `recognize()` in each family, and the MQTT and IPFIX tests check failed verification, re-encoding and authoring |
| `QGI-RI-0025` | **Families are compile-time dependencies;** nothing loads plugins or dynamic libraries. | Static | Met |
| `QGI-RI-0026` | **An optional strict-validation helper** applies rules an application chooses (encoding, character set, lengths); the library never applies it by itself. | Test | Target |

## 4. Transport helpers (optional)

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0030` | **Transport lives in the CLI, never in the library** (`QGI-SEC-0005`), and no codec requires it: UDP receive and send, TCP client, HTTP XML-RPC client. A UDP receive helper MAY join a multicast group only when the caller supplies both a numeric multicast group address and a numeric local interface address. It MUST validate those addresses, join only that interface, never all interfaces, and never choose a group itself. | Static | CLI implements numeric UDP receive and send, including IPv4 multicast on an explicit local interface, and loopback HTTP; the library has no transport |
| `QGI-RI-0031` | **Numeric addresses supplied by the caller;** no DNS, no discovery, no broadcast search; a receiver binds exactly what it is given and nothing defaults to every interface. | Test | Met in the CLI (Numeric addresses; fldigi defaults to 127.0.0.1:7362; only loopback TCP; planted DNS and non-loopback cases) |
| `QGI-RI-0032` | **Bounded buffers and queues; drops counted by reason;** no sender filtering, rate limiting or replies unless the caller configures them. | Test | Target |

## 5. Quality, stability and supply chain

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0040` | **Passes every `QGI-SPEC-001` test vector for its six families**, both directions where defined. | Test | Partly Met (401 WSJT-X, 1,260 N1MM, 650 fldigi, 35 qgi vectors; 1,654 embedded re-encoding checks; other families Target) |
| `QGI-RI-0041` | **Every decoder fuzzed with arbitrary input, the event-JSON reader included; fuzz targets assert no panic, hang or unbounded allocation.** | Test | Met for implemented families (Public-API fuzz harnesses; fldigi decode, association, field commands, and exact round trips seeded from vectors) |
| `QGI-RI-0042` | **Unsafe code is forbidden in every crate except the declared `-ffi` boundary crate,** whose root denies `unsafe_op_in_unsafe_fn` and whose every `unsafe` block carries a `SAFETY` comment; proved by planted cases in policy tooling. | Static | Met at 0.2.0-beta.1: every crate root forbids unsafe code except `qso-graph-interop-ffi`, which denies `unsafe_op_in_unsafe_fn` and justifies each block with `SAFETY`; planted policy tests reject unsafe code outside that exact package and undocumented blocks (SECURITY.md) |
| `QGI-RI-0043` | **Semantic versioning checked by `cargo-semver-checks`** against the last published release, in CI. | Static | Target |
| `QGI-RI-0044` | **Every public item documented with an example compiled as a test.** | Static | Target |
| `QGI-RI-0045` | **MSRV stated and tested.** | Test | Partly Met (`rust-version = "1.99"`) |
| `QGI-RI-0046` | **Dependencies from crates.io with compatible version ranges and a committed `Cargo.lock`, no native code in what ships, through `cargo-vet`, `cargo-deny` and `cargo-audit`.** Exact pins only as a recorded exception. | Static | Met (compatible ranges, committed lockfiles, pure Rust shipped graph except `zmij`'s comment-only compiler barriers, admitted by exact version and form, deny/vet/audit; optional conformance hash audit recorded) |
| `QGI-RI-0047` | **The conformance kit is exported** behind `conformance`: the vector runner, round trip, truncation at every prefix, limits, and a fuzz-target template, so a third-party family meets the same standard. | Test | Met (exported runner, hash, round trip, prefixes, limits and fuzz template) |
| `QGI-RI-0048` | **1.0 requires the core model and public codec interface to carry, without change, a release family of every protocol class and the `qgi` family:** datagram (WSJT-X and N1MM), request/response (fldigi), publish/subscribe (PSK Reporter MQTT), templated (PSK Reporter IPFIX), and `qgi` event carriage over UDP and TCP. Evidence includes partial and multiple frames, faults, unavailable methods, retained publications, template/session boundaries and nested native evidence, as applicable. | Inspection, Test | Target (Request/response class now implemented; publish/subscribe release-family gate remains; templated IPFIX mapping is implemented) |
| `QGI-RI-0049` | **The first release (0.x) requires, for WSJT-X, N1MM Logger+ and fldigi:** the codec passing every vector of its family in both directions where defined, `qg-interop listen` and `decode`, the simulator (`QGI-RI-0061`, `QGI-RI-0064`), and the C ABI (`QGI-RI-0050` to `QGI-RI-0054`), with the CLI and simulator shipped as signed standalone programs that need no Rust toolchain. Any further family shipped in it meets every requirement for that family. | Inspection | Target (fldigi codec, decode, poll, and mapped simulator implemented; C ABI implemented; signing and packaging remain) |

## 6. Other languages

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0050` | **A C ABI** for C and C++ programs, which can then use the library without changing their own design (WSJT-X and fldigi are C++), and through it Python, .NET and Node, so the library is not Rust-only; every pointer and length checked; returned memory freed only by the library. | Test | Met (qso-graph-interop-ffi; Rust vector tests and linked C consumer for all three families) |
| `QGI-RI-0051` | **Foreign-caller ownership and lifetimes** are documented for every input, output and handle, including null/zero-length cases and the matching library release function. | Test, Inspection | Met (generated header and docs/C-ABI.md; pointer, token, buffer ownership and lifetime tests) |
| `QGI-RI-0052` | **Foreign-caller failures** use stable status codes and an explicit error-message lifetime; Rust panics never unwind across the ABI. | Test | Met (stable integer categories, thread-local error lifetime, catch_unwind on every export, planted panic) |
| `QGI-RI-0053` | **Foreign-caller data representations** declare byte lengths, string encodings, absent/null/empty distinctions and ABI version negotiation. | Test, Inspection | Met (length-delimited UTF-8 JSON and raw bytes; ABI 1 equality check; preservation and version tests) |
| `QGI-RI-0054` | **Foreign-caller concurrency** declares handle thread safety, reentrancy and any callback lifetimes; callers are never required to infer these from Rust types. | Test, Inspection | Met (internally serialized handles; cross-thread calls and buffer release tests; no callbacks) |

## 7. The proofs

Each delivery proves the specification works from a different side. Each uses the public API only
(`QGI-RI-0002`).

The simulator is also a standalone product: developers in any language test their own programs
against the peers' real wire protocols, without linking the Rust library.

| ID | Requirement | Verify | Status |
|---|---|---|---|
| `QGI-RI-0060` | **CLI, `qg-interop`:** for each family, `listen` prints events (newline-delimited JSON per `QGI-SER-0004`, or a readable line), and `decode` turns a captured file into events. Proves codec and serialization against real traffic. | Test, Demo | Partly Met (WSJT-X/N1MM listen and decode; fldigi file/stdin decode and HTTP poll print specification NDJSON; live-peer capture evidence in QGI-RI-0063) |
| `QGI-RI-0061` | **Simulator playback, `qg-interop sim`:** for every family in the release, play scripted traffic and captures using the peer's real wire protocol as that peer would send it, including `qgi` UDP and TCP event carriage. | Test, Demo | Met for WSJT-X ALL.TXT/script, N1MM scripted contest/SO2R traffic, fldigi scripted RX text over loopback XML-RPC, native UDP captures, and qgi UDP event carriage; TCP event carriage and remaining family helpers: Target |
| `QGI-RI-0062` | **QSO Graph Desktop:** consumes the library's events for live monitoring (Desktop 0.8.0's monitor panel and tabs), with Desktop's own policy (transports, senders, display rules) in Desktop. Proves the specification in a real application. Evidence, not a release condition: Desktop depends on Interop, never the reverse. | Test, Demo | Target |
| `QGI-RI-0063` | **Interoperability is shown against real peers,** in addition to vectors and the simulator: captures from all release families are decoded, including WSJT-X, N1MM Logger+, fldigi, PSK Reporter MQTT publications and IPFIX submissions, and independently produced `qgi` messages. Where a peer sends a response, that response is observed. PSK Reporter evidence uses existing operational captures; tests never connect to the service (`QGI-RI-0067`). | Demo | Partly Met: WSJT-X, N1MM, fldigi XML-RPC, MQTT, JTTYText, and live WSJT-X and fldigi IPFIX evidence done; independent qgi evidence remains pending (table below). |
| `QGI-RI-0064` | **Simulator responses:** for every request/response or command-capable release family, answer or react as the peer would: fldigi XML-RPC replies and faults, WSJT-X reactions where it sends any, and other mapped family behavior. Do not invent an acknowledgment where the native protocol sends none. | Test, Demo | Met for fldigi Annex E mapped simulator replies/faults and state reactions (serialized loopback poll/controller tests and planted failures); WSJT-X mapped reactions implemented; remaining release-family helpers: Target |
| `QGI-RI-0065` | **Local PSK Reporter IPFIX collector:** accept submissions as the service would and report, per record, malformed content and departures from the published submitter rules (`QGI-PSI-0002`). Diagnostics identify record/Set locations and distinguish parse errors, rule violations, recommendations and unconfirmed policy; message-level failures identify affected records when boundaries are known. Session timing and duplicate checks use scripted test state. | Test, Demo | Implemented; source-derived vectors and scripted observer state, no live service probe |
| `QGI-RI-0066` | **Local PSK Reporter MQTT spot feed:** provide a local broker/feed that publishes the family's real MQTT topics, payloads and retain behavior to clients under test. | Test, Demo | Target |
| `QGI-RI-0067` | **Local PSK Reporter testing:** tests never connect to the real PSK Reporter, including its submission, diagnostic-listener and MQTT endpoints; all simulated service roles and test clients use local endpoints. | Test | Target |
| `QGI-RI-0068` | **Desktop simulator integration:** replacing `qso-graph-sim` in QSO Graph Desktop's suites is a coordinated change to `QGD-INT-0024`. | Test | Simulator side ready: drop-in options and independent Desktop capture checks; Desktop suite swap: Target in Desktop |


### QGI-RI-0063 live-peer evidence

[Capture provenance and test counts](../docs/PROTOCOL.md#live-peer-captures-2026-11-1415)
separate received bytes from synthetic vectors. “Done” below means the peer's
supplied capture evidence is stored and checked, not that all wire inputs are
valid or all release-family evidence is complete.

| Peer evidence | Status | Evidence and limits |
|---|---|---|
| WSJT-X | Done | 3.3.0 PR build live FT8 audio path: 20 datagrams, four Decode messages, own 4/4 validation; earlier beta6: 40 Heartbeat/Status datagrams. All decode without errors. |
| N1MM Logger+ | Done (capture audit) | 1.0.11480: 126 complete broadcasts decode, nine sent QSY commands checked, subsequent RadioInfo observed. Four incomplete XML payloads are explicitly rejected; the requested zero-error capture criterion remains unmet. Annex D.8.1 gives record evidence. |
| fldigi | Done | 4.2.13: 61 requests, 60 received replies including unknown-method fault; one empty timeout, slow get_char_rates rerun recorded. Annex E.8.1. |
| PSK Reporter MQTT | Done | Existing anonymized 460-record capture, all records decoded; Annex G and pskreporter-mqtt.json fixture. |
| JTTYText | Done | Existing 22 type 19 datagrams from installed Windows/macOS builds; Annex B.9 and wsjtx-jtty19.json fixture. Published v3.3.0-beta16: 14 more, live and WAV, decode and re-encode exactly. |
| PSK Reporter IPFIX from live WSJT-X | Done (both versions) | Normal live FT8 audio, 3.0.2 and 3.3.0-beta6: two submissions each; all four decode without errors. Receiver fields and six sender records match same-capture Decode/Status evidence; second submissions repeat templates and receiver data without sender data. Annex H.5. |
| PSK Reporter IPFIX from live fldigi | Done | 4.2.13 receiving another 4.2.13 through a virtual audio cable: one 256-byte submission, receiver information and three PSK31 spots; zero decode errors/skips, exact submission encoding, and transmitter-log correlations. Literal zero-Hz frequencies and long receiver template confirmed without codec changes. Annex H.6. |
| Independently produced qgi messages | Pending | Existing profile/vector/carriage tests are synthetic (Annex I); no new independent peer capture supplied here. |

## 8. Decisions

| # | Decision | State |
|---|---|---|
| D1 | **Names.** Product and specification **QG Interop**; repository and crate `qso-graph-interop`, with `-cli` (command `qg-interop`) and later `-ffi`; family names `wsjtx`, `n1mm`, `fldigi`, `pskreporter-mqtt`, `pskreporter-ipfix`, `qgi`. No `-core` crate. | Decided 2026-11-11; qgi added 2026-11-12 |
| D2 | Withdrawn 2026-11-14: JS8Call is out of scope. | Withdrawn |
| D3 | **Licence:** GPL-3.0-or-later for the library, the specification, its schema and its vectors, like everything in QSO Graph. A closed-source program can implement the specification; it cannot link the library. | Decided 2026-11-11 |
| D4 | **Round trip:** never lossy; the native message is kept and common-field canonicalizations are listed (`QGI-SPEC-001` `QGI-MOD-0007`). | Decided 2026-11-12 |
| D5 | **Default features:** what a plain `cargo add` brings. | Open |
| D6 | **Where the specification lives:** here, in `spec/`, beside its reference implementation. It can move to its own repository if its release pace ever differs from the code's. | Proposed |

## 9. Issue #5 review disposition

This task closes the specification review items for native protocol version versus mapping revision
(`QGI-MOD-0039`), a notification kind for Clear (`QGI-MOD-0003`, Annex B), distinct instant and
time-of-day types (`QGI-MOD-0006`), and required versus omitted versus null text (`QGI-SER-0002`,
Annex A). It supplies the core field catalog, WSJT-X mapping, event schema and independent versioned
vectors needed to implement those decisions. These are specification closures, not evidence that
the current implementation conforms. The second pass adds field-built commands, publish/subscribe
evidence, bounded caller-scoped template state and result events as specification targets; no Rust
implementation change is part of that pass. The third pass closes producer conformance through
`qgi` event carriage (`QGI-VEC-0004`, Annex I), specifies all-family simulator service roles and the
full 1.0 class gate, and records PSK Reporter submitter obligations. The generated C header and
foreign-caller contracts (`QGI-RI-0015`, `0050`–`0054`) are now implemented and tested. Annexes E, G and H still
have the profile work marked open in each annex; Annex D specifies N1MM with live-capture questions; implementation alignment and real-peer proofs
remain Target. D5 and D6 remain as recorded above.

**Review pass, 2026-11-15.** Each issue #5 item was checked against this repository after
0.2.0-beta.1. This pass adds value-domain stability to `QGI-GEN-0005`, states that an fldigi codec
takes no method list (Annex E, `QGI-FLD-0012`), aligns `QGI-RI-0012`, `0024`, `0030` and `0042` with
the code and the policy files, gives PSK Reporter MQTT its own family error and wraps every
family's public failures (including `recognize()`) in its family error, and makes
`docs/NORMALIZATION.md` cite the requirements it describes. Publication is settled in
`QGI-SPEC-001`: its status paragraph keeps the specification a draft until QG Interop 1.0, when it
becomes 1.0.0, and every release attaches the exact specification; §10 gives the change, errata and
adoption process. The migration contract is complete: the library, CLI and C ABI moved to the
specification's JSON before 0.1.0, and QSO Graph Desktop's move onto the library is tracked there.
