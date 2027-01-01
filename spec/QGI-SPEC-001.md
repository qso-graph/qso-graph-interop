<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# QGI-SPEC-001: the QG Interop specification

**Status: draft 0.3.0, 2027-01-01.** The core, WSJT-X, N1MM and fldigi mappings, schema and conformance
vectors are specified. Annex G defines offline PSK Reporter MQTT revision 1; Annex H defines PSK Reporter IPFIX revision 1; Annex D defines the dated N1MM
profile and Annex I defines event carriage and its vectors; all six families are planned for the first
release. Reference implementation alignment and real-peer interoperability remain separate work.
This specification remains a draft, and promises no compatibility, until QG Interop 1.0 (the gate in
`QGI-RI-0048`); it becomes 1.0.0 in that same release. Every QG Interop release attaches the exact
specification it implements (`qgi-spec-<version>.tar.gz`), so a released version never changes.

QG Interop **defines a specification, as ADIF does, and others
implement it**. QSO Graph proves it with a reference implementation for WSJT-X, N1MM Logger+ and fldigi,
plus PSK Reporter MQTT and IPFIX and QG Interop's own `qgi` event carriage.
It delivers the implementation in a CLI,
a simulator and QSO Graph Desktop
(`QGI-RI-001`).

**This specification is independent of programming languages, libraries and operating systems.** Conformance is defined by `QGI-GEN-0003` and §7.

### Scope boundaries (informative)

| Interface | Scope |
|---|---|
| COM and DDE | Not in scope: Windows-only interprocess communication. |
| Serial CAT radio control | Not in scope: belongs to a separate radio-control project. |
| rigctld | Designed for, not yet mapped: Annex Z.1. |
| DX cluster | Designed for, not yet mapped: Annex Z.2. |
| ADIF over UDP | Designed for, not yet mapped: Annex Z.3. |
| KISS | Designed for, not yet mapped: Annex Z.4. |

## 0.1 How this document works

**`QGI-GEN-0009` — One fact, one place.** Every normative statement lives here once, with an ID; other documents
cite it. The words MUST, MUST NOT, SHOULD and MAY are used as RFC 2119 defines them.

| Area | Covers |
|---|---|
| `QGI-GEN` | Purpose, terms, conformance classes, versioning of this specification |
| `QGI-MOD` | The event model: envelope, kinds, fields, value types |
| `QGI-SER` | The JSON representation |
| `QGI-MAP`, `QGI-CLS` | Mapping and protocol-class rules common to every family |
| `QGI-WSJ`, `QGI-N1M`, `QGI-FLD`, `QGI-PSM`, `QGI-PSI`, `QGI-QGI` | Official family mappings |
| `QGI-EXT` | Families and fields defined by others |
| `QGI-VEC` | Test vectors and conformance |
| `QGI-SEC` | Security considerations |

**Verify methods (informative):** `Test` (a test vector or automated check), `Inspection` (read against this text).

## 1. General

| ID | Requirement | Verify |
|---|---|---|
| `QGI-GEN-0001` | **Purpose: many to many.** This specification defines one event model and a mapping for each native protocol, so N peers and M applications need N + M integrations rather than N × M. Applications construct shared commands from fields without learning native byte layouts. | Inspection |
| `QGI-GEN-0002` | **Terms.** A *peer* is a program or service whose native protocol QG Interop maps, including station software and PSK Reporter. A *family* is a named native protocol profile; a *protocol class* defines framing and envelope rules shared by families. A *native message* is one class-framed input. An *observed event* represents a decoded message or record and carries its native evidence. A *command event* is an application-built control awaiting encoding. | Inspection |
| `QGI-GEN-0003` | **Conformance classes.** A **codec** decodes native messages into zero or more events and, where defined, encodes commands into native messages. A **consumer** reads events; a **producer** writes events. A conformance claim MUST name its role, families and specification version. | Inspection |
| `QGI-GEN-0004` | **Protocol, not policy.** This specification defines what a message means, not what an application does with it. Who may send, which transports are enabled, what is displayed, stored or logged, and any content rule stricter than the family's are the application's decisions. | Inspection |
| `QGI-GEN-0005` | **Versioning.** The specification MUST use `MAJOR.MINOR.PATCH`; the envelope identifies that version. A MINOR release MAY add kinds, optional fields, operation tokens, context enum values and families, but MUST NOT make a field required, change an existing type, unit, default or meaning, or narrow an existing field's value domain. | Test |
| `QGI-GEN-0006` | **PATCH scope.** A PATCH release MUST change only wording, examples or vector corrections. | Inspection |
| `QGI-GEN-0007` | **Major boundary.** A consumer MUST reject an event with a different MAJOR version. | Test |

## 2. The event model

| ID | Requirement | Verify |
|---|---|---|
| `QGI-MOD-0001` | **Envelope.** An event MUST contain `spec` (version string; `0.3.0` here), `family` (registered name), `mapping` (positive annex revision), `kind` (string), `context` (object) and `fields` (object). | Test |
| `QGI-MOD-0002` | **Context.** `context` MUST contain observer-supplied `direction` (`from_application`, `to_application`, `unknown`) and `exchange` (`notification`, `request`, `response`, `unknown`); observer-supplied `source_id`, `target_id` and `correlation_id` are optional text. An observer without that knowledge MUST supply `unknown` for each enum; a codec MUST preserve the supplied context without inferring identities or exchange roles from the message. | Test |
| `QGI-MOD-0003` | **Kinds.** The registered kinds are `decode`, `radio_state`, `qso_logged`, `qso_changed`, `qso_deleted`, `spot`, `receiver_information`, `score`, `control`, `result`, `notification`, `lifecycle`, `ambiguous` and `native`. | Test |
| `QGI-MOD-0004` | **Common fields.** A codec MUST map fields according to Annex A and its family annex, without inventing values or deriving them from free text; a native field that is absent MUST leave its common member absent. The representability exceptions are `QGI-MOD-0006` and `QGI-MOD-0013`. | Test |
| `QGI-MOD-0005` | **Absent, null and empty are distinct** wherever the family distinguishes them, and the event preserves the distinction. | Test |
| `QGI-MOD-0006` | **Time types.** An `instant` MUST be an RFC 3339 UTC string ending in `Z`; a `time_of_day` MUST be `HH:MM:SS` in UTC without a date. Both carry fractional seconds only to the native precision. A local, unresolved-zone, invalid or null native time MUST leave its common member absent; the original remains in `native`. Annex A assigns a type to each time field. | Test |
| `QGI-MOD-0007` | **Lossless evidence.** An observed event MUST preserve exact native bytes, including unmapped fields and extensions, according to its protocol class, except semantic event carriage (`QGI-QGI-0004`); its family annex MUST list common-field canonicalizations. | Test |
| `QGI-MOD-0008` | **Reading never acts.** Mapping a native message to an event never changes `native` and never sends anything. Encoding an event into a native message is an explicit operation, and whether to send the result is the application's decision (`QGI-GEN-0004`); the event's kind is not an authorization. | Inspection |
| `QGI-MOD-0009` | **Native object.** When present, `native` MUST contain `format` (class/profile format token) and `data` (canonical padded RFC 4648 base64), and MAY contain an informative family-defined `message` object. | Test |

### 2.1 Text

| ID | Requirement | Verify |
|---|---|---|
| `QGI-MOD-0010` | **Text is carried exactly as the family sent it.** A codec MUST NOT strip, replace, normalize or truncate characters. Text that is not valid in its declared encoding is carried as its raw code units. | Test |
| `QGI-MOD-0011` | **All text in an event is untrusted**, including text supplied by the observer (§8). This specification does not define which characters an application may display; that is application policy (`QGI-GEN-0004`). | Inspection |
| `QGI-MOD-0012` | **Native boundaries.** A family annex MUST select a protocol class from §4.1, define its native message and identify framing bytes separately from content bytes. | Test |
| `QGI-MOD-0013` | **Common integers.** Every integer common field MUST lie in −9,007,199,254,740,991 through 9,007,199,254,740,991; a native integer outside that range MUST leave the common member absent. Frequencies MUST use integer hertz. | Test |
| `QGI-MOD-0014` | **Radio label.** The common `fields.radio` object for `decode`, `radio_state`, `qso_logged`, `qso_changed`, `qso_deleted` and `spot` MUST contain only the family-carried parts: `instance` (text) and/or `number` (common integer); omit the object if neither part is carried. Each family annex MUST define those parts. A radio labels equipment or a program instance, never sender identity, and MUST NOT fill `context.source_id` (`QGI-MAP-0004`). | Test |
| `QGI-MOD-0015` | **Hop history.** Optional `via` MUST be an array of at most eight objects, each containing `family: "qgi"` and the receiving observer's `context`, and no other defined members. Only carriage appends hops (`QGI-QGI-0004`); the event's own context is unchanged. Unknown future members follow reader compatibility and producer strictness. | Test |
| `QGI-MOD-0016` | **Control radio selection.** A `control` event's `fields.radio` MUST use the radio object shape in `QGI-MOD-0014`, with only the caller-supplied parts permitted by its family annex for commands and only native-carried parts for observations. | Test |

### 2.2 Observations and commands

| ID | Requirement | Verify |
|---|---|---|
| `QGI-MOD-0030` | An observed event MUST carry `native`; carriage preserves the original observation/command distinction (`QGI-QGI-0004`). | Test |
| `QGI-MOD-0031` | A command event MUST have `kind: "control"` and omit `native`. | Test |
| `QGI-MOD-0032` | `control`, `notification` and `ambiguous` MUST carry `fields.operation` from Annex A or the family annex. | Test |
| `QGI-MOD-0033` | A command MUST place its arguments in `fields` and its target in `wire_id` when the family uses a target ID. | Test |
| `QGI-MOD-0034` | An observed event MUST include `native_version` only when its native input declares a version, and `wire_id` only when the family carries an ID. | Test |
| `QGI-MOD-0035` | A command MUST omit `native_version`; the caller supplies the encoding version as an encoding option. | Test |
| `QGI-MOD-0036` | A family MUST use the shared operation token and argument names in Annex A for the same action. | Test |
| `QGI-MOD-0037` | An operation specific to one family MUST use `<family>.<token>` (for example, `wsjtx.highlight_callsign`). | Test |
| `QGI-MOD-0038` | A `result` MUST carry `fields.status` (`ok` or `error`); a native application error is a successfully decoded result, not a codec error. | Test |

**`QGI-MOD-0039` — Command distinction.** The narrow discriminator is presence of `native`, with no new envelope flag: even an observed
`control` carries it. Annex F removes `native` from the unconditional `required` list and uses
`if` (absence of `native`) / `then` (`kind` fixed to `control`, required `fields.operation`, and
no `native_version`) / `else` (required `native`). Schema cannot establish that a producer
truthfully distinguishes a wire observation from an application-built command; the codec API does.
After encoding, decoding the produced bytes yields an observed event with native evidence; the
command input is not mutated. Native and mapping versions are independent.

## 3. JSON representation

| ID | Requirement | Verify |
|---|---|---|
| `QGI-SER-0001` | **An event's interchange form is one JSON object (RFC 8259, UTF-8)**, valid against the JSON Schema published with each version of this specification. | Test |
| `QGI-SER-0002` | **Text.** Valid text MUST be a JSON string; a family’s explicit null MUST be JSON `null`, empty text `""`, and a missing field an omitted member. Text invalid in its declared encoding MUST use the matching encoding wrapper, `{"utf8_bytes": [...]}` (integers 0–255) or `{"utf16_units": [...]}` (integers 0–65535, including unpaired surrogates). These forms also apply to text in `wire_id`, context and the optional structured view. | Test |
| `QGI-SER-0003` | **Binary64 floating point:** a finite value is a JSON number written so that a correctly rounding reader recovers the same bits; a non-finite value is the string `ieee754:` followed by 16 lowercase hexadecimal digits of its bits, preserving NaN payloads. A consumer that cannot read numbers with correct rounding MUST use the native message instead. | Test |
| `QGI-SER-0004` | **Sequences.** An event sequence MUST use newline-delimited JSON (NDJSON), one object per record, with each record at most 1,048,576 UTF-8 bytes excluding its line delimiter; an observer that would emit a larger record MUST fail atomically with `oversized`, returning no events or state updates. The bound applies to the actual compact UTF-8 interchange record, including optional structured views and `via`, before publication. Arbitrary pretty printing is not the bounded representation. | Test |
| `QGI-SER-0005` | **Compatible reading.** A consumer reading a newer MINOR of the same MAJOR MUST ignore unknown members, treat unknown kinds as `native`, unknown context enums as `unknown`, and unknown families as kind `native` with uninterpreted fields; it MUST preserve any native evidence and the original command when evidence is absent. The same compatible-reading rules apply to a newer additive mapping revision even at the same specification version; §4 gives the outcome table. A recognized view MUST NOT rewrite the preserved event used for carriage. Such a command is not encodable without a supported family, mapping revision and operation. | Test |
| `QGI-SER-0006` | **Compatible writing.** A producer writing for an older reader of the same MAJOR MUST retain everything that version requires. | Test |
| `QGI-SER-0007` | **Duplicate members.** An event with duplicate member names at any object depth MUST be rejected as `malformed`; this is a parsing rule that JSON Schema cannot express. | Test |
| `QGI-SER-0008` | **Equality.** Events MUST be compared as parsed values, independent of object member order, using binary64 values for floating fields and exact integers otherwise; base64 data remains exact. | Test |
| `QGI-SER-0009` | **Validation profiles.** A reader MUST use Annex F's open reader schema plus applicable parsing, compatibility and semantic checks. A producer MUST validate newly authored output with `producer_strict=true`: the reader schema plus rejection of every member not defined by the declared base version, family mapping and explicitly selected extension profile, recursively in the envelope, context, hops, common fields, radio, colors, headers, dependencies and structured view. The family's structured-view catalog supplies its allowed nested members. Producers MUST use known kinds and context tokens and their declared version. When forwarding preserved carried content whose specification version or family mapping revision is newer than the reader supports, a producer MUST use the reader profile for that content and MUST validate the appended `via` hop strictly on its own. The test runner exposes this flag as `--producer-strict`. A schema-only success is not semantic verification. | Test |
| `QGI-SER-0010` | **Observer budget.** Each observer-supplied `context`, including a context recorded in `via`, MUST occupy at most 4,096 bytes in compact UTF-8 JSON; exceeding that declared bound MUST return `oversized` atomically. The original context and up to eight hop contexts together fit the 65,536-byte reserve used in Annex B's output proof. | Test |

## 4. Mapping rules for every family

| ID | Requirement | Verify |
|---|---|---|
| `QGI-MAP-0001` | **Every family's mapping is pinned to released source or a dated published document**, named with its version and a cryptographic hash, and re-pinned only by a new revision of the family's section. | Inspection |
| `QGI-MAP-0002` | **Additive revisions; never guess.** A new mapping revision MUST follow the MINOR rules in `QGI-GEN-0005`: only new native types, optional fields or operations, never changed meaning, types, units, defaults or newly required fields. A codec MUST follow its family’s version and type rules, returning a skip for an unknown future version or unknown type rather than interpreting an encoding it does not know, unless the family explicitly defines an opaque `native` fallback after its isolation and resource validation. Such a fallback MUST preserve exact evidence without interpreting the unknown encoding and MUST report native verification as `unavailable` (`QGI-MAP-0015`). | Test |
| `QGI-MAP-0003` | **Limits are declared per family** (largest message, largest field, and the largest admissible native message whose largest observation including structured views fits `QGI-SER-0004`) and checked before a codec allocates; a message beyond them is an error, not a truncation. | Test |
| `QGI-MAP-0004` | **No identity from the wire.** A wire ID, an application or station label, or a network address is data, not proof of who sent the message, and never fills `source_id`. | Inspection |
| `QGI-MAP-0005` | **Atomic errors.** On malformed input or any other message error, a decoder MUST return no events and commit no state updates for that message. | Test |
| `QGI-MAP-0006` | **Outcomes.** A decoder MUST return either a successful ordered collection of zero or more events and zero or more skip notices, or one error categorized as `truncated`, `oversized`, `malformed`, `unsupported_version` or `invalid_value`. | Test |
| `QGI-MAP-0007` | **Check precedence.** A decoder MUST check size, framing or magic, version, type and body in that order where those concepts apply; a family annex MUST specify record/template ordering within the body. | Test |
| `QGI-MAP-0008` | **Error categories.** A codec MUST use `truncated` for missing bytes of a required or begun field, `oversized` for a declared resource bound exceeded, `malformed` for invalid framing or structural encoding, `unsupported_version` for an explicitly unsupported version (a future native version is skipped on decoding) and `invalid_value` for a structurally complete but disallowed value. | Test |

| ID | Requirement | Verify |
|---|---|---|
| `QGI-MAP-0009` | A skip MUST use `future_version`, `unknown_type` or `unknown_template`, including readable native version/type and a record or Set location where applicable. | Test |
| `QGI-MAP-0010` | Command encoding MUST use only `fields`, `fields.operation`, `wire_id`, the selected family/mapping and explicit encoding options, without requiring prior native bytes. | Test |
| `QGI-MAP-0011` | Missing required command arguments or disallowed argument values MUST return `invalid_value`. | Test |
| `QGI-MAP-0012` | Re-encoding an observed event from its native evidence MUST be a separate explicit operation from command encoding. | Test |
| `QGI-MAP-0013` | A family MUST publish command-to-byte reverse vectors, including missing and out-of-range arguments, for each defined sending type. | Test |
| `QGI-MAP-0014` | Exceeding a declared state or event bound MUST return `oversized` atomically; codecs MUST NOT silently evict a live template to accept the message. | Test |
| `QGI-MAP-0015` | **Revision outcomes.** A reader supporting family revision r MUST apply the table below. Native verification MUST require both a supported native version and a native type defined by r; recognizing a kind, type or operation alone is insufficient (`QGI-MAP-0002`). It MUST return native verification separately from the event, for example as an API validation status or validation report with `verified`, `unavailable` or an error; it MUST NOT add an event member. `unavailable` MUST NOT be presented as verified or sufficient to authorize a command. A command encoder MUST reject every unsupported mapping revision as `unsupported_version`, even if it recognizes the operation. | Test |

The following table is normative under `QGI-MAP-0015` and `QGI-SEC-0010`.

| Input for a reader supporting revision r | Recognized reading | Native consistency / encoding outcome |
|---|---|---|
| Observation at revision ≤ r, supported native version | Full known reading | Check all defined mapped content against native evidence; disagreement is `invalid_value`. |
| Observation at revision > r, known kind and supported native version | Read common fields known to the reader; ignore additions in the recognized view | Check native types defined by r using r's mapping, ignoring additive fields. Other native types yield `unavailable`; preserve the event and evidence. |
| Observation at any revision, known kind or type but unsupported native version | Read as `native` with uninterpreted fields; preserve the original event and evidence | `unavailable`, or the family's specified unsupported-version error; never `verified`. Do not interpret the native type or payload using a supported version's layout. For WSJT-X, apply `QGI-WSJ-0013` before reading type or ID. |
| Observation at revision > r, unknown kind | Read as `native`, uninterpreted fields | `unavailable`; preserve the original event and evidence. |
| Command at a revision the encoder does not support, including a known operation | Preserve for reading; no encoding | `unsupported_version`. |

### 4.1 Protocol classes

**`QGI-CLS-0033` — Class selection.** The class rules below select the native evidence boundary. A new family using these rules needs
only an annex; it does not add envelope members. A genuinely new class requires a core/schema
revision before introducing native envelope members.

| ID | Requirement | Verify |
|---|---|---|
| `QGI-CLS-0001` | **Datagrams.** `native.data` MUST contain the complete datagram payload. | Test |
| `QGI-CLS-0002` | **Delimited streams.** `native.data` MUST contain one complete framed message excluding only its outer delimiter; embedded newlines and escape bytes remain exact. | Test |
| `QGI-CLS-0003` | **Request/response.** The family MUST define request and response boundaries (HTTP XML-RPC: one body excluding HTTP headers; text streams: one complete reply, potentially multiple lines). | Test |
| `QGI-CLS-0004` | A response whose interpretation depends on its request MUST receive that request's method/operation from the caller; absent that association it MUST remain `native` rather than infer the method. | Test |
| `QGI-CLS-0005` | Request/response association MUST preserve caller-supplied `correlation_id` without inventing one from message order. | Test |
| `QGI-CLS-0006` | For HTTP XML-RPC, `native.data` MUST contain exactly one complete request or response body, excluding HTTP headers. | Test |
| `QGI-CLS-0010` | **Publish/subscribe.** A decoded PUBLISH MUST carry `native.topic` (text), `native.retained` (boolean retain flag) and `native.data` (exact payload bytes). Optional `native.qos` is an integer 0–2; absent means not supplied, with no implied QoS. | Test |
| `QGI-CLS-0011` | A retained PUBLISH MUST remain marked retained and MUST NOT be represented as a new observation solely because it was delivered now. | Test |
| `QGI-CLS-0012` | Broker connections, subscriptions, credentials and delivery acknowledgments MUST remain outside the codec, which decodes one caller-supplied PUBLISH. | Inspection |
| `QGI-CLS-0013` | Families MUST NOT add native envelope members beyond `format`, `data`, `message` and those listed by their selected class; family-specific structured members belong inside `native.message`. | Test |
| `QGI-CLS-0020` | **Templated records.** A valid templated message MUST produce one event per decoded data record in wire order; a template-only message MUST produce no events. | Test |
| `QGI-CLS-0021` | A stateful decoder MUST scope cached templates by a caller-supplied session key plus the native observation domain; IPFIX session keys identify the exporter's transport session, not merely its domain or Template ID. | Test |
| `QGI-CLS-0022` | A stateful codec MUST declare finite maxima for sessions, templates per session, bytes per template, cached dependency bytes and events per message before allocation. | Test |
| `QGI-CLS-0023` | A stateful codec MUST provide caller reset of one session or all sessions. | Test |
| `QGI-CLS-0024` | State expiration MUST use caller-supplied time/expiry input, never an internal clock. | Test |
| `QGI-CLS-0025` | Unknown-template data MUST be skipped as `unknown_template` without guessing record boundaries; for IPFIX this skips the remaining Data Set and identifies its Set index and Template ID. | Test |
| `QGI-CLS-0026` | A templated event MUST carry `native.data` (exact record bytes), `native.template` (exact Template or Options Template Record bytes used), `native.header` (all message header fields), `native.set_id`, `native.set_index`, `native.record_index` (zero-based indexes), and `native.message_data` (exact enclosing message bytes, including padding and unrelated Sets). | Test |
| `QGI-CLS-0027` | A templated event using other records to supply common fields MUST carry those records and their templates, headers and Set IDs in `native.dependencies`, in dependency wire order, sufficient to check the event without session state. | Test |
| `QGI-CLS-0028` | IPFIX `native.header` MUST contain unsigned integers `version`, `length`, `export_time`, `sequence_number` and `observation_domain_id` in their RFC 7011 header ranges. | Test |
| `QGI-CLS-0029` | IPFIX template management MUST follow RFC 7011 §§8–8.4: process received Sets in order, treat identical UDP Template IDs/definitions as refreshes, replace changed definitions for the same scoped ID, and ignore UDP withdrawals. | Test |
| `QGI-CLS-0030` | An IPFIX codec MUST NOT infer UDP export order from arrival order or a sequence number; it MUST declare its template lifetime/reordering policy and avoid retroactively reinterpreting emitted records. | Test |
| `QGI-CLS-0031` | A publish/subscribe event MUST use `native.format: "mqtt_publish"`. | Test |
| `QGI-CLS-0032` | An IPFIX record event MUST use `native.format: "ipfix_record"`. | Test |

**`QGI-CLS-0034` — Supporting records and ordering.** For IPFIX, [RFC 7011 §§8.2, 8.4 and 9.3](https://www.rfc-editor.org/rfc/rfc7011.txt)
distinguish export-time validity from arrival order. This profile skips unknown-template Sets
immediately instead of buffering them; a later template does not recover a previous skip. Identical
IDs in different sessions/domains are unrelated. Sequence numbers count data records, not messages.
The UDP replacement rule is not permission to infer the template of an earlier datagram. An annex
must resolve reordering and lifetime policy explicitly; neither broker nor exporter networking
belongs inside this pure codec. Each `native.dependencies` entry is an object containing base64
`data`, base64 `template`, `header` in the same class shape, and `set_id`. An absent dependency
array means there were no supporting records; it cannot conceal evidence used to populate fields.

## 5. The official families

Each family's full mapping (native message → kind, field by field, both directions) is an annex.

The first release covers these six families. Delivery-order numbers remain stable; `qgi`
adds event carriage using the existing datagram and stream classes. Annex letters are stable.

| Order | Class | Family | Annex |
|---|---|---|---|
| 1 | Binary datagrams over UDP | WSJT-X (`wsjtx`) | B |
| 2 | XML datagrams over UDP, External UDP Broadcasts | N1MM Logger+ (`n1mm`) | D |
| 3 | Request and response, XML-RPC over HTTP | fldigi (`fldigi`) | E |
| 5 | Publish/subscribe over MQTT | PSK Reporter live feed (`pskreporter-mqtt`) | G |
| 6 | Templated binary IPFIX over UDP | PSK Reporter reception reports (`pskreporter-ipfix`) | H |
| 7 | Event JSON over UDP or NDJSON over TCP | QG Interop (`qgi`) | I |


| ID | Requirement | Verify |
|---|---|---|
| `QGI-WSJ-0001` | **WSJT-X** (`wsjtx`) MUST follow [Annex B](annex-b-wsjtx.md), mapping revisions 1–3: revision 1 covers types 0–16 and schemas 1–3 at released source `v3.0.2` (tarball SHA-256 `8483a851bcb6455f5787de87b89efdf90e928842debde036e287e93e7f3837bd`); revision 2 adds types 17–18 and revision 3 adds type 19, both at published source `v3.3.0-beta16` (tarball SHA-256 `5d562341bc3d0ccc2a06e56ed67e7e3f95b588facc0d9dd86a09e1a8ecf8a1c6`), accepted in B.9 under `QGI-WSJ-0002`. | Test |
| `QGI-WSJ-0002` | **Provisional family mappings.** A `wsjtx` mapping revision MAY be built from WSJT-X pre-release source only when its annex marks it **provisional** and names the exact tag and tarball SHA-256, or from a proposed upstream change pinned by repository, full commit and patch SHA-256. The maintainer MAY instead accept a **published** upstream pre-release as a final pin; the annex MUST then name the exact tag, commit and tarball SHA-256, who accepted it, the date and the reason, and it is not provisional. A proposed change cannot be accepted this way. A QG Interop pre-release whose version is exactly `X.Y.Z-beta.N` (N is a positive decimal integer without leading zeros) MAY ship provisional mappings only when the CHANGELOG section for that exact version lists every provisional mapping with its pin in the B.8 format. Any other version MUST NOT ship with a provisional mapping. At the general WSJT-X release, every mapping built from pre-release source, provisional or accepted, MUST be checked against that release's source and re-pinned, and any provisional mark removed; if a layout differs, a new mapping revision MUST follow WSJT-X; if the proposal changes or is rejected, the mapping MUST follow WSJT-X. The reserved marker is defined in Annex B.8 and enforced by `scripts/release_check.py`; the release gate applies to every family annex and catalog. | Test |
| `QGI-N1M-0001` | **N1MM Logger+** (`n1mm`) MUST follow Annex D, mapping revision 1, for the dated External UDP Broadcasts appendix and example layouts, including inbound `radio_setfrequency` and `Spectrum`. | Test |
| `QGI-FLD-0001` | **fldigi** (`fldigi`) MUST follow Annex E, mapping revision 1, pinned to released `4.2.13`; actual method availability is caller-supplied, never inferred from a version label. | Test |

| ID | Requirement | Verify |
|---|---|---|
| `QGI-PSM-0001` | **PSK Reporter MQTT** (`pskreporter-mqtt`) MUST follow Annex G revision 1 for caller-supplied captured messages; no broker transport is part of the codec. | Inspection |
| `QGI-PSM-0002` | **Input context.** Decode one captured topic/payload with retain and optional QoS; apply Annex G's explicit capture defaults. | Test |
| `QGI-PSM-0003` | **Topic grammar.** Enforce exact Annex G layouts and all topic/component bounds. | Test |
| `QGI-PSM-0004` | **Agreement.** Reject topic/payload disagreement atomically; compare four-character locator prefixes without regard to case, preserving full locators. | Test |
| `QGI-PSM-0005` | **JSON.** Enforce duplicate rejection, exact known types/ranges and all parser bounds; preserve unknown values and null/empty/absent evidence. | Test |
| `QGI-PSM-0006` | **Mapping.** Use spot and receiver-information kinds, native-only undefined fields, exact bytes and no metadata joins or network. | Test |
| `QGI-PSM-0007` | **Verification.** Verify against exact topic/payload evidence and reject mapped or structured inconsistencies. | Test |
| `QGI-PSM-0008` | **Expansion.** Enforce Annex G's output limits and exact event admission. | Test |
| `QGI-PSI-0001` | **PSK Reporter IPFIX** (`pskreporter-ipfix`) MUST follow Annex H revision 1, using RFC 7011 over UDP and the pinned PSK Reporter information elements. | Inspection |
| `QGI-QGI-0001` | **QG Interop events** (`qgi`) MUST follow the event-carriage profile in Annex I, mapping revision 1. | Test |

### 5.1 Family output-budget status (informative)

| Family | Largest native input admitted within the 1 MiB observation budget |
|---|---|
| `wsjtx` | 65,507 bytes; the full common and structured upper bound is 973,268 bytes (B.7). |
| `qgi` | UDP: 65,507 bytes. TCP: frame limit 1,048,576 bytes, subject to exact output admission; guaranteed compact-event budget 1,044,444 bytes with a maximal receiving context (Annex I). |
| `n1mm` | 65,507 bytes; the full common and structured upper bound is 972,500 bytes (D.7). |
| `fldigi` | 262,144-byte HTTP body; 128-byte method name; 8,192 XML elements; 1,024 array values; 256 struct members; 32 params. E.7 proves the full released list fits 1 MiB; larger inputs also require the actual compact-output check (the sufficient universal body guarantee is 71,155 bytes). |
| `pskreporter-ipfix` | 60,000-byte UDP message; H.3 bounds record, template, message, supporting-record evidence, and structured view to 632,768 bytes and 63,584 JSON elements. |
| `pskreporter-mqtt` | 16,384-byte payload, 512-byte topic; Annex G bounds structured/common/evidence output below 235,000 bytes and 16,384 JSON elements. |

## 6. Families and fields defined by others

| ID | Requirement | Verify |
|---|---|---|
| `QGI-EXT-0001` | **Anyone may define a family** without changing this specification, by publishing its mapping in the form of §5 with its own test vectors (§7). | Inspection |
| `QGI-EXT-0002` | **Extension family names** MUST use `x-` followed by a reversed domain name controlled by the definer, a dot and a name (for example, `x-org.example.myfamily`), using lowercase ASCII letters, digits, dots and hyphens with nonempty dot-separated components. | Test |
| `QGI-EXT-0003` | **Extension fields** MUST use the same controlled reversed-domain prefix as `QGI-EXT-0002`; unknown extension fields follow `QGI-SER-0005`. | Test |
| `QGI-EXT-0004` | **Adoption.** A MINOR release MAY adopt a family under an official name; the former extension name MUST remain an accepted alias. | Inspection |
| `QGI-EXT-0005` | **Stable names.** A published family name MUST NOT be reused for another meaning. | Inspection |

## 7. Test vectors and conformance

| ID | Requirement | Verify |
|---|---|---|
| `QGI-VEC-0001` | **Versioned suite.** A specification release MUST publish its schema and positive, negative and compatibility vectors identifying base version, family revision, supplied input/context and expected outcome. | Test |
| `QGI-VEC-0002` | **Vectors are produced independently of any one implementation** (from the family's published definition) and, where possible, checked against captures from the real peer. | Inspection |
| `QGI-VEC-0003` | **Codec conformance.** A codec MUST meet every normative requirement applicable to its declared family and pass its versioned vectors in both defined directions; passing vectors alone does not excuse a requirement violation. | Test |
| `QGI-VEC-0004` | **Producer conformance.** A producer MUST emit `qgi` native messages carrying events that validate against their declared version's producer profile (`QGI-SER-0009`) and meet all applicable specification requirements, including version compatibility and Annex I's framing and bounds; the suite's positive and negative carriage vectors establish the sending contract. A producer need not decode another family's wire protocol to conform. | Test |
| `QGI-VEC-0005` | **Consumer conformance.** A consumer MUST meet applicable normative requirements, read the suite’s positive events, reject invalid events, and implement both directions of version compatibility as demonstrated by the compatibility vectors. | Test |
| `QGI-VEC-0006` | **Independent families.** A family defined by others MUST publish its own vectors against the base version it names; it need not republish for each later base version. | Inspection |
| `QGI-VEC-0007` | **Informative view comparison.** A vector runner MUST compare the normative event with `native.message` omitted and, when a view is emitted and an `expected_message` oracle is supplied, compare that view separately as parsed values. | Test |

## 8. Security considerations

| ID | Requirement | Verify |
|---|---|---|
| `QGI-SEC-0001` | **Identity.** An event MUST NOT be treated as authentication of its sender; authenticated transport, when present, is an application boundary outside the codec. | Inspection |
| `QGI-SEC-0002` | **All text is untrusted** (`QGI-MOD-0011`). An application that displays text in a terminal, a web page or any interpreter must neutralize it for that medium. | Inspection |
| `QGI-SEC-0003` | **A codec must be safe on any input:** bounded memory and time, and no failure beyond an error result, for every byte sequence. | Test |
| `QGI-SEC-0004` | **`control` events can transmit.** WSJT-X's Reply, HaltTx and FreeText, N1MM's `radio_setfrequency` and fldigi's setters change what a station does on the air; an application enables each deliberately. | Inspection |
| `QGI-SEC-0005` | **Pure codecs.** A codec MUST perform no I/O: no socket, file, process, clock, environment or logging access. | Inspection |
| `QGI-SEC-0006` | **XML isolation.** An XML codec MUST NOT resolve external entities, DTDs, schemas, files or network resources, and MUST reject a document containing a DOCTYPE as `malformed`. | Test |
| `QGI-SEC-0007` | **Parser bounds.** Every family MUST declare bounds on nesting depth, element count, attribute count, numeric token length and decoded text expansion, or mark each inapplicable for a fixed binary format. | Inspection |
| `QGI-SEC-0008` | **Stream recovery.** A stream family MUST declare a maximum frame size and a resynchronization boundary after malformed or oversized input, including delimiter/escape handling or caller reset when no safe boundary exists. | Test |
| `QGI-SEC-0009` | **Context trust.** An application MUST treat serialized context from storage or another peer, including a carried `qgi` event's `context` and every `via` entry on arrival, as untrusted unless it trusts that boundary. | Inspection |
| `QGI-SEC-0010` | **Consistency.** An observed event whose mapped fields or envelope disagree with its native evidence MUST be rejected as `invalid_value`; an informative `native.message` MUST NOT override that evidence. The mapping-revision outcome table limits which native types can be checked. For `qgi`, compare the preserved carried event and appended hop under Annex I and `QGI-SER-0008`; its original native evidence is still checked only with a supported original-family decoder. Carriage adds no verification. | Test |
| `QGI-SEC-0011` | **Delivery semantics.** This specification promises no ordering, deduplication or replay protection; applications acting on controls or QSO changes MUST handle those properties themselves. | Inspection |


## 9. Open profile questions (informative)

These are narrow readings to resolve when the placeholder annexes are pinned; they do not block
the completed WSJT-X profile or authorize guessing:

1. Resolved in Annex E (`QGI-FLD-0051`, `0054`, `0055`): fldigi text insertion and
   transmission use separate ordered bodies with caller orchestration and no atomicity claim.
2. Resolved in Annex G: receiver information is a separate event. No cross-message
   software join is admitted. Undefined receiver payload meanings remain native.
3. Resolved in Annex H: `receiver_information` is independent of a reception; a spot joins exactly
   one receiver from its own message with complete dependency evidence. H.0 reconciles old scope
   and spelling differences; H.3 defines caller session keys, explicit expiry cutoffs and resets.

## 10. Changes, errata and adoption (informative)

This specification changes only through reviewed pull requests to its repository; anyone may propose
a change by opening an issue. Versions follow `QGI-GEN-0005` to `QGI-GEN-0007`: an erratum that
corrects wording without changing a requirement's meaning is a PATCH release (`QGI-GEN-0006`); a new
family, kind, optional field or value is a MINOR release; anything that breaks a conforming reader
or writer waits for the next MAJOR. A released version is immutable: its files are attached to the
QG Interop release that implements it, and a correction is a new release, never an edit. The QSO
Graph maintainer decides what is adopted. Families defined by others follow §6 and need no adoption
here.

## Annexes

**`QGI-GEN-0008` — Incorporated annexes.** The requirements in Annexes A, B, D, E, H and I are normative; their tables are incorporated by reference.
D defines the N1MM profile and its capture questions; H defines IPFIX decoding, submission profiles, and local observer rules. I defines carriage.
Annex F is the machine-readable event shape; parsing and mapping rules also apply. Its open string
registries accept additions from newer MINOR versions. A schema check alone cannot establish that
a family name is registered, a native version or mapping is supported, a JSON string contains only
valid Unicode text, a time resolves at native precision, or the native/common views agree. The
applicable codec and consumer checks establish those properties. Common-field schemas apply to
recognized official families; a third-party family publishes its profile constraints with its vectors.

- **A.** [Common fields](annex-a-fields.md).
- **B.** [WSJT-X mapping, revisions 1–3](annex-b-wsjtx.md).
- **D.** [N1MM Logger+ mapping, revision 1](annex-d-n1mm.md).
- **E.** [fldigi](annex-e-fldigi.md).
- **F.** [JSON Schema 2020-12](schema/qgi-event-0.3.0.schema.json).

- **G.** [PSK Reporter MQTT revision 1](annex-g-pskreporter-mqtt.md).
- **H.** [PSK Reporter IPFIX revision 1](annex-h-pskreporter-ipfix.md).
- **I.** [QG Interop event carriage](annex-i-qgi.md).
- **Z.** [Informative extension design check](annex-z-design-check.md).

The [vector format and coverage](vectors/README.md) describe the versioned suite. Annex G defines offline capture decoding; Annex H additionally records submitter obligations. Annexes B, D, E, G and I define
normative profiles and vectors. Reference-implementation evidence is recorded
separately in [QGI-RI-001](QGI-RI-001.md); Annex D has an implemented
N1MM reader and command writer. Annex E specifies the implemented, pinned fldigi
profile. Annex G records capture-only MQTT evidence and its source limitations.
Profiles and vectors do not establish live-peer conformance.

## Version history

### 0.3.0 (2027-01-01)

- Added WSJT-X mapping revision 2 (types 17 and 18, InhibitStatus and TxInhibit) and revision 3 (type 19, JTTYText), pinned to published WSJT-X `v3.3.0-beta16`, with their `decode` and `radio_state` fields, vectors and captured evidence. Revision 1 is unchanged.

- `QGI-WSJ-0002`: the maintainer may accept a published upstream pre-release as a final pin, recorded in the annex. Provisional mappings still ship only in betas.

### 0.2.0 (2026-11-16)

- Added Annex G revision 1 for offline PSK Reporter MQTT captures, strict agreement, bounded JSON, additive spot fields and QoS, independent capture vectors and decoder fuzzing.

- Added Annex H revision 1 for PSK Reporter IPFIX, receiver-information catalog events, source indicators, bounded template state, WSJT-X/fldigi submission profiles, local collection diagnostics, vectors, and fuzzing.

- Added Annex B.8's rules for marking and releasing provisional mapping revisions (`QGI-WSJ-0002`); no WSJT-X revision is provisional in 0.2.0, and the WSJT-X mapping remains revision 1.

- Removed the reserved `js8call` family and Annex C because no mapping or producer existed; a 0.2.0 reader treats a `js8call` event from a 0.1.0 producer as an unknown family under `QGI-SER-0005` (kind `native`, fields uninterpreted, evidence preserved), and no release family uses the withdrawn TCP-JSON class 4.
