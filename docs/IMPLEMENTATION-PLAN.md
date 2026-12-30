<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# rlg - Plan

**Output correctness and delivery guarantees still hold rlg back; the fixes are designed, but the breaking release cannot be scheduled until its breaks are announced.**

This plan audits `sebastienrousseau/rlg` at `9422375` on 2026-12-30 (release 0.0.23, with 0.0.24 prepared) against tracing-subscriber with tracing-appender, fastrace, logforth, spdlog-rs and the OpenTelemetry Rust SDK. The five engineering categories average 6.0, up from 5.6, because the security and documentation releases of November were never credited; no Rust code has changed since then. The Repository Standard averages 7.8. The gap to 10 is correct output on every format and path (F7 to F11), delivery guarantees that are public and proven (F15, F18, F28), and gates that are required checks rather than jobs that merely run.

| Field | Value |
| --- | --- |
| Status | Accepted |
| As of | 2026-12-30 |
| Baseline | `sebastienrousseau/rlg` at `9422375`, release 0.0.23 |
| Family | rlg (11 crates), rustlogs.github.io |
| Owner | Sebastien Rousseau |
| Next review | 2027-01-29 |
| Plan version | 7 (history in section 14) |
| View | [claude.ai/artifact/3aRpVsUaqQUZXUL1odYgXJ](https://claude.ai/artifact/3aRpVsUaqQUZXUL1odYgXJ) |

**Key Figures:**

| Figure | Value | Source |
| --- | --- | --- |
| Engineering average out of 10, up from 5.6 | 6.0 | section 5, scored 2026-12-30 |
| Downloads in the last 90 days, of 142,263 all-time | 21,380 | crates.io API, 2026-12-30 |
| Breaks announced for M2 | 0 | `DEPRECATIONS.md`, 2026-12-30 |

**Engineering Scorecard:**

| Category | Score | Gap to 10 |
| --- | --- | --- |
| Architecture and Features | 5 | 5 |
| Performance and Resources | 6 | 4 |
| Security and Supply Chain | 8 | 2 |
| Verification and Reliability | 5 | 5 |
| Product, DX and Observability | 6 | 4 |
| **Average** | **6.0** | |

Scored by Claude on 2026-12-30 from the evidence below (was 5, 6, 7, 5, 5 on 2026-12-09); not re-scored by the maintainer.

## 1. Status

### Status on 2026-12-30

No Rust source has changed since 0.0.23 (`git diff --stat a261ef6 9422375 -- crates` lists manifests and one README), so every open finding of plan 6 still stands except the documentation and packaging points corrected in section 6. `main` gained dependency updates and the move of the API docs to docs.rustlogs.com. 0.0.24 is prepared as a maintenance release (six audited updates, the portfolio standards, this plan in the repository), so M2, the breaking release, becomes 0.0.25 and every later milestone moves one release on. The breaks are still not announced in `DEPRECATIONS.md` (F38), which is the first task and waits on decision D7.

| Measure | Value | How It Was Measured |
| --- | --- | --- |
| Release | 0.0.23 (2026-11-28); 0.0.24 prepared on `feat/v0.0.24`, not merged | `gh release list -R sebastienrousseau/rlg -L 3`, 2026-12-30 |
| `main` HEAD | `9422375` | `git log -1 origin/main`, 2026-12-30 |
| Default branch CI | Green at `9422375`: CI, Docs, cargo-vet, Examples Smoke, Feature combinations, Fuzz Smoke, Kani, Loom, Miri, no_std, Scorecard | `gh run list -b main`, 2026-12-30 |
| Tests | 888 passed, 0 failed on the 0.0.24 branch (macOS) | `cargo test --workspace --all-features --locked`, 2026-12-30 |
| Crates on crates.io | 11 of 11 at 0.0.23 | crates.io API per crate, 2026-12-30 |
| Merged since plan 6's baseline | 8 pull requests, #262 to #277, all maintenance | `gh pr list --state merged`, 2026-12-30 |
| OpenSSF Scorecard | 8.4 | api.securityscorecards.dev, run of 2026-12-29 |
| cargo-vet exemptions | 170 (172 in plan 6; bar: under 40) | `grep -c '^\[\[exemptions' supply-chain/config.toml`, 2026-12-30 |
| Third-party crates | 233 in the lockfile, shrink-only baseline | `scripts/dependency-baseline.json`, 2026-12-30 |
| Coverage | At or above the 95% floor (tarpaulin); the exact figure was not recorded | `ci / Coverage` (required), green at `9422375` |
| Open alerts | 0 Dependabot, 0 code scanning, 0 secret scanning | `gh api repos/sebastienrousseau/rlg/{dependabot,code-scanning,secret-scanning}/alerts?state=open`, 2026-12-30 |
| Open issues and PRs | 0 and 2 (#275 and #278, Dependabot, both folded into 0.0.24) | `gh issue list`, `gh pr list`, 2026-12-30 |
| Security advisories filed | 0 | `gh api repos/sebastienrousseau/rlg/security-advisories`, 2026-12-30 |
| rustlogs.com | 0.0.23 live (HTTP 200), Scorecard 7.5 (7.1 in plan 6) | `curl https://rustlogs.com/`, Scorecard run of 2026-12-29 |

| Item | State | Evidence | What Is Left |
| --- | --- | --- | --- |
| P0.1 rlg-mcp reads only under a root [WP-S1] | Partial | PR #253; `DEPRECATIONS.md` row for `--root` | `--root` required on or after 2027-02-26; `Root::resolve` fuzz target; advisory (D9) |
| P0.2 No injection in any renderer [WP-S2] | Done | PR #253; `crates/rlg-core/src/record/escape.rs` | Nothing |
| P0.3 OTLP endpoint and credentials [WP-S3] | Done | PR #253 | Nothing; plaintext credentials are P2.3 [WP-X1] |
| P0.4 Files created safely, rotation without loss [WP-S4] | Partial | PR #253 | `O_NOFOLLOW` and retention limits |
| P0.5 Secrets out of config and requests [WP-S5] | Partial | PR #253 | `save_to_file` never writes expanded values; `RLG_` prefix |
| P0.6 CI and repository hardening [WP-S6] | Done | PR #253; ruleset active, no bypass actors | Nothing |
| P0.7 Deprecation entries for the break [WP-G1] | Blocked | `DEPRECATIONS.md` lists only `--root` | The whole item, after D7 |
| P0.15 Maintenance release 0.0.24 | Next | Branch `feat/v0.0.24`, prepared | Review, merge, tag |
| M2 (0.0.25): P0.8 to P0.14, P1.1 to P1.4 | Next | No branch yet | All of it; what may break waits on D7 |
| M3 to M9 (0.0.26 to 0.0.35) | Open | Section 7, Release Map | Everything |

**Next:** release 0.0.24 (P0.15), then decide D7 so that P0.7 [WP-G1] can announce the breaks; P0.11 [WP-C4] and P1.16 [WP-Q1] break nothing and wait on nobody.

### Earlier Status

- 2026-12-09: plan 6, reformatted to the plan standard; content and scores carried over, not re-verified.
- 2026-11-29: M1 shipped as 0.0.21; 0.0.22 and 0.0.23 added as non-breaking releases; #259 and #260 unreleased on `main`; M2 next, its breaks not announced.
- 2026-11-28: milestones renumbered; 0.0.22 became a docs and standards release.
- 2026-11-27: plan accepted from the audit of 0.0.20 at `1f95916`.

## 2. Decisions

### Open

| ID | Question | Options | Recommendation | Blocks |
| --- | --- | --- | --- | --- |
| D7 | How does the M2 break fit the deprecation policy (`docs/POLICIES.md`, Deprecation), given that none of its breaks is listed in `DEPRECATIONS.md`? | A: 0.0.25 only announces (warnings, `#[deprecated]`, `DEPRECATIONS.md` rows) and every break ships in the first release at least 90 days later; B: treat the output fixes that restore a specification (P0.8 [WP-C1], P0.9 [WP-C2], P0.12 [WP-C5]) as bug fixes in 0.0.25, say so in the policy, and send the API breaks through option A; C: exempt 0.0.x from the policy | B: the double newline and off-spec OTLP are bugs users want fixed now, and the API breaks still get their 90 days. Every month without an answer moves the break a month: announced on 2026-12-30, it could ship on 2027-03-30 at the earliest | P0.7 [WP-G1], all M2 items that break |
| D8 | When does the bearer token for non-loopback rlg-mcp binds land? The 0.0.21 notes promised it for 0.0.24 "with WP-X2's token support", but WP-X2 is in M9 (0.0.33) and 0.0.24 is a maintenance release | A: pull the token half of P2.4 [WP-X2] into 0.0.25; B: keep it in 0.0.33 with the start-up warning until then | A: it is a security control on a network listener, and 0.0.21 already warns; the change still needs a `DEPRECATIONS.md` row (D7) | P2.4 [WP-X2] |
| D9 | File a GitHub security advisory (and CVE request) for rlg-mcp up to 0.0.20 reading any path, pointing to 0.0.21? Decision 6 allows it; none exists | A: prepare the advisory text for the owner to file; B: record it in `SECURITY.md` only; C: do nothing | A: the issue is public in this plan and fixed in a release; an advisory reaches `cargo audit` and Dependabot users on old versions. Prepared for the owner, never filed by an agent | P0.1 [WP-S1] |

### Made

| ID | Decision | Date | Effect on the Plan |
| --- | --- | --- | --- |
| D1 | Business model: purely open source, for now | 2026-11-27 | Drops P2.8 [WP-X3] (audit mode) and the OAuth half of P2.4 [WP-X2] (P2.9); P1.14 [WP-B1] and rlg-mcp stay, for adoption |
| D2 | Default sink is stdout on every OS; journald and os_log become explicit choices | 2026-11-27 | P1.4 [WP-D1] in M2 (0.0.25) |
| D3 | Remove the ELF and W3C formats; make CLF real NCSA CLF; keep Apache only as Combined Log Format for HTTP records | 2026-11-27 | P0.12 [WP-C5] in M2 (0.0.25) |
| D4 | No second maintainer now; revisit after 0.0.29 | 2026-11-27 | Falls after M7, now 0.0.30. Section 5 ceilings stay; Scorecard alerts #6 and #76 stay dismissed |
| D5 | rlg-mcp `--root` defaults to the current directory with a warning from 0.0.21, required from the first release on or after 2027-02-26 | 2026-11-27 | P0.1 [WP-S1] residual; replaces the earlier 0.0.24 target |
| D6 | The rlg-mcp fix ships publicly on `feat/v0.0.21`, not through a private advisory fork; an advisory can point to it afterwards | 2026-11-28 | P0.1 [WP-S1] shipped in 0.0.21; D9 follows |
| D11 | Insert 0.0.22 (docs and standards, rustlogs.com joins lockstep) and 0.0.23 (`rlg-core`) as non-breaking releases | 2026-11-28 | M2 to M9 each move later; M2 was then 0.0.24 and M9 ended at 0.0.34; one release later since 2026-12-30 |
| D12 | Deprecations first: a removal or contract change ships only after 90 days and one release in `DEPRECATIONS.md` | 2026-11-28 | Every breaking item carries a `DEPRECATIONS.md` entry; source of F38 |
| D10 | Re-score the five engineering categories and C1 to C8 before M2, not with it | 2026-12-30 | Done with this update, at `9422375`: section 5 |

## 3. Snapshot

**What it does.** rlg is a near-lock-free structured logging library for Rust: a 65,536-slot ring buffer, formatting deferred to a flusher thread, and 14 output formats, with satellites for OTLP export, MCP log access, redaction, and tower and tracing bridges. The hot path (`ingest()`) takes no lock and does no formatting. This plan takes it from today's scores to 10/10 in every engineering category and the eight Repository Standard categories.

**Stack.** A Rust workspace (minimum Rust 1.89.0) of 11 crates released in lockstep (rlg, rlg-core, rlg-cli, rlg-ebpf, rlg-mcp, rlg-otlp, rlg-redact, rlg-report, rlg-test, rlg-tower, rlg-wasm) and an `xtask`; about 18,100 source and 9,800 test lines; `rlg-core` is `no_std` + `alloc`. 15 ADRs, 3 migration guides, an mdBook manual, 16 workflows and 17 required checks. Loom, Kani, Miri, Fuzz Smoke (5 targets), cargo-vet and semver-checks run but are not required. 233 third-party crates in the lockfile.

**Family.** `rlg` (the 11 crates, 0.0.23) and `rustlogs.github.io` (rustlogs.com, 0.0.23 live at `c7b41bf`), released in lockstep; full table in section 12.

**The plan.** Plan 6 of 2026-12-09 lived only on its page; the repository still carried plan 3. Plan 7 replaces both. M1 (0.0.21) shipped with residuals; 0.0.22, 0.0.23 and the prepared 0.0.24 are releases without a milestone; M2 (0.0.25) is next; M3 to M9 (0.0.26 to 0.0.35) are open. **Where it stands:** delivery guarantees and output correctness hold it back most. **What changes:** M2 fixes the output and resets the API once; M3 makes config drive the pipeline and makes flush and shutdown safe; M7 proves the performance claim against named competitors. **Why now:** the record format and the sink API are about to be depended on (142,263 all-time downloads, 21,380 in the last 90 days, crates.io 2026-12-30); each later break costs more callers. **Cost:** 12 more releases (0.0.24 to 0.0.35), two of them breaking; roughly 60 to 80 working days if a person does it (Inferred, from the efforts in section 7).

### Drift Between the Plan and the Code

| Plan Says | Code or Repository Says | Action |
| --- | --- | --- |
| 0.0.24 is M2, the breaking release | `feat/v0.0.24` holds audited updates and standards work, no break | M2 to M9 each move one release later; P0.15 records 0.0.24 |
| `docs/POLICIES.md`: breaks ship 90 days and one release after their entry | `DEPRECATIONS.md` has one row (`--root`); none of the M2 breaks is listed | F38; D7; P0.7 [WP-G1] |
| The 0.0.21 notes promise the rlg-mcp bearer token for 0.0.24 | 0.0.24 does not carry it | D8 |
| Drops are silent (F15) | They are counted in `TuiMetrics` (`crates/rlg/src/engine.rs:140`); what is missing is a public snapshot, write-error counts and a choice of policy | F15 corrected |
| Releases carry no SLSA provenance (F35) | `release.yml:383` attests every archive with GitHub's build provenance; the file is not attached to the release, which is where Scorecard looks | F35 corrected |
| `glama.json` has a wrong volume mount and tool count (F32) | It mounts `/logs`, passes `--root /logs` and names the four tools | F32 narrowed |
| The README feature table and an anchor drift; the tutorial is stale (F17, F34) | The `config` default matches `Cargo.toml`, the anchor is gone, the tutorial reads the journal with `-t rlg` | F17 and F34 narrowed |
| The C2 gate says `cargo semver-checks` is "already required" | It runs but is not a required check (ruleset, 2026-12-30) | F37; P1.17 [WP-Q2] |
| The repository's `docs/IMPLEMENTATION-PLAN.md` is the plan | It was three versions behind the page | F41; P0.15 |

## 4. Commercial Lens

| Pillar | Answer |
| --- | --- |
| What | A logging library whose hot path takes no lock and does no formatting, with first-party OTLP and MCP outputs. D1 makes it purely open source for now: there is no paid tier. The cut line, if one is ever drawn, is the deferred audit mode (P2.8 [WP-X3]: hash-chained, write-ahead `AuditFileSink`) and hosted MCP with OAuth. |
| Why us | Lockstep ownership of the whole family (core, exporters, MCP server, website) and the verification stack already in CI (loom, Kani, Miri, fuzz, cargo-vet). No funding or proprietary asset; say so. |
| Why now | OpenTelemetry logs are stable and the OTel Rust SDK is at 0.33 (crates.io, 2026-12-30); agents read logs over MCP; the EU AI Act Article 12 logging duty applies to Annex III systems from 2027-12-02, the one dated demand signal for audit mode. |
| Why this investment | Correctness (old C1) and reliability (old C3) are below 5, so adoption would spread defects; every item here either fixes a defect or turns a claim into a gate. It displaces new satellites, which P2.5 [WP-X4] freezes until each is finished or labelled. |
| Expected returns | Adoption, measured as crates.io downloads (21,380 in the last 90 days on 2026-12-30, up from 15,937 on 2026-11-29) and dependents; de-risking for adopters through the category gates. No revenue model under D1. |

**Not in scope commercially:** telemetry in the library or the CLI, any network call the user did not configure, and gating security fixes behind a paid tier.

### The 2027 Horizon

- **OpenTelemetry logs are stable.** The OTel Rust SDK is at 0.33 (crates.io, 2026-12-30); structured logging is moving to OTLP, so spec-conformant OTLP log records (P0.9 [WP-C2], P2.1 [WP-O1]) are table stakes.
- **Agents read logs over MCP.** rlg-mcp is the adoption path for agent tooling; it must read only under a root and authenticate remote binds (P0.1 [WP-S1], P2.4 [WP-X2]).
- **EU AI Act Article 12.** The logging duty applies to Annex III systems from 2027-12-02, the one dated demand signal for audit mode (P2.8 [WP-X3], cut under D1; revisit when a user asks for it).

### Competitors

Downloads are all-time and last-90-days from the crates.io API on 2026-12-30. Vendor claims are their own and were not independently checked.

| Tool | Adoption | Best At | Where rlg Stands |
| --- | --- | --- | --- |
| tracing-subscriber 0.3.24 with tracing-appender 0.2.6 | 894.1 M / 256.3 M; appender 183.2 M / 61.8 M | The default: ecosystem, per-layer filtering, spans | rlg loses on ecosystem and filtering (F20); differs with a lock-free queue and first-party OTLP and MCP without the SDK |
| fastrace 0.7.19 | 8.7 M / 1.4 M | Low-overhead tracing | Not a log formatter; rlg has no published comparison yet (F27) |
| logforth 0.34.0 | 1.3 M / 0.26 M | Composable appenders over `log` | Has the appender trait rlg lacks today (F14) |
| spdlog-rs 0.6.0 | 0.38 M / 0.13 M | spdlog-style sinks and async | Similar target audience; rlg's claim to be faster is unmeasured (F27) |
| opentelemetry_sdk 0.33.1 | 335.9 M / 103.3 M | Spec-complete OTLP for all signals | rlg's OTLP logs are off-spec today (F8); rlg aims at OTLP without the SDK's weight |
| rlg 0.0.23 | 0.14 M / 0.021 M | The subject of this plan | The subject of this plan |

Vector is a collector, not a library; it is in the audit's baseline for output and sink behaviour only.

#### Table Stakes rlg Lacks

- Per-target filtering (F20, P1.7 [WP-A3]).
- A composable sink or appender trait (F14, P1.1 [WP-A1]).
- Spec-conformant OTLP log records (F8, P0.9 [WP-C2]).
- A published, reproducible benchmark against named competitors (F27, P1.14 [WP-B1]).

#### Advantages rlg Can Own

- **The gap we can own.** A Rust logger whose hot path never locks or formats, that speaks spec-conformant OTLP logs and MCP natively, with its delivery guarantees (old C3) proven under loom and Kani rather than claimed.

### Research Baseline

| Work | Idea | Use in rlg | Mark |
| --- | --- | --- | --- |
| OpenTelemetry Logs Data Model and OTLP/JSON | One record shape and severity scale for every backend | P0.9 [WP-C2], P2.1 [WP-O1] | Kept |
| Model Context Protocol, logging notifications | `notifications/message` is the method clients read | P0.12 [WP-C5] | Kept |
| ArcSight CEF 25, GELF 1.1, Elastic Common Schema 8, NCSA log formats | A format named after a specification follows it | P0.12 [WP-C5] | Kept |
| systemd journal native protocol | Binary field framing and memfd for large entries | P0.13 [WP-C6] | Kept |

No academic work is used as a source: the plan implements specifications.

## 5. Scored Audit

Scored by Claude on 2026-12-30 at `9422375`; not re-scored by the maintainer. The five categories group the ten of the 2026-11-27 audit, whose IDs stay in brackets. Security and Supply Chain and Product, DX and Observability rise because 0.0.21 and 0.0.22 shipped after that audit; the other three rest on code that has not changed. No category is 10, and none can be until its gate is a required check.

### Engineering Scorecard

| Category | Score | Primary Bottleneck | Key Unlock to 10 |
| --- | --- | --- | --- |
| Architecture and Features | 5/10 | Off-spec output (F7, F8, F9, F11) and a closed sink enum with config that never reaches the pipeline (F14, F19) | P0.8 [WP-C1] to P0.12 [WP-C5], P1.1 [WP-A1], P1.6 [WP-A2]; a required `conformance` job |
| Performance and Resources | 6/10 | Formatting on the producer (F22), two syscalls per record (F24), no published comparison (F27) | P1.9 [WP-P1], P1.11 [WP-P3], P1.14 [WP-B1] with a regression gate |
| Security and Supply Chain | 8/10 | rlg-mcp root not required and no token (F1, F2); 170 vet exemptions (F36); provenance not attached to the release (F35) | P0.1 [WP-S1], P2.4 [WP-X2], P1.16 [WP-Q1], P2.7 [WP-K1] |
| Verification and Reliability | 5/10 | No public loss counts and a terminal shutdown (F15, F18); loom and Kani test models, none required (F28) | P1.2 [WP-R1], P1.5 [WP-R2], P1.15 [WP-V1] |
| Product, DX and Observability | 6/10 | No engine metrics (F29), surprising default sink and unlabelled satellites (F17, F33) | P2.1 [WP-O1], P1.4 [WP-D1], P2.5 [WP-X4], P2.7 [WP-K1] |

#### Architecture and Features: 5 to 10

Mapped from C1 Correctness and standards conformance (4; gate: none yet, `conformance` job planned) and C2 Architecture and extensibility (5; gate: `cargo semver-checks` runs, not required, F37). Rounded mean of 4.5.

**Strong.** 0.0.21 escaping fixed injection in every renderer (P0.2 [WP-S2]); `rlg-core` (`no_std` + `alloc`) since 0.0.23.

**Blockers.**

- F7, F8, F9, F11 still present at `9422375`: double newlines, off-spec OTLP, `Log::build` hard-coding MCP, formats off their specs.
- Closed sink enum (F14), config never reaches the pipeline (F19), exhaustive public enums (F16).

**Plan blind spots.** The C2 gate assumed `cargo semver-checks` was already a required check; it is not (F37).

**The 10/10 bar.** [C1] (1) Every record is framed exactly once: one `\n` per record on stdout and file; journald uses the native protocol with binary framing for values containing newlines. (2) `LogFormat::OTLP` and rlg-otlp's log export validate against the OTLP/JSON protobuf mapping (`opentelemetry-proto` v1.x schema): `timeUnixNano` and `observedTimeUnixNano` as decimal strings, attributes as `KeyValue[]`, `severityNumber` on the 1 to 24 scale, ids omitted when absent, `eventName` when set. (3) Every named format either follows its specification (CEF 25, GELF 1.1, ECS 8.x, MCP `notifications/message`, logfmt quoting rules) or is removed or renamed; no invented "ELF" or "W3C" lines. (4) Every builder setting takes effect on every path (`Log::fire`, `log` facade, `tracing`, macros). (5) Every output parses back with rlg's own reader (`rlg-cli`), for every format that has a reader. [C2] (6) Sinks are a trait; stdout, file, rotating file, journald, os_log, OTLP and test capture are implementations; fan-out is a sink. (7) `Config` drives the whole pipeline (sink, format, level, filters, rotation, retention) and hot-reload re-applies it. (8) Filtering is per target (`RUST_LOG` directive grammar) and reloadable without restarting the flusher. (9) Public enums that will grow are `#[non_exhaustive]`; internal fields are private; no feature-dependent variants on public enums. (10) No dependency cycles between workspace crates. **Gate:** a `conformance` CI job (an OTLP collector container, `otel/opentelemetry-collector-contrib` pinned by digest, receives rlg's logs and spans and its `debug` exporter output is checked), snapshot tests per format and a fuzz target that renders random records in every format and re-parses them; `cargo semver-checks` as a required check, a `public-api` diff check, `cargo hack check --each-feature`, and an ADR for every change to these rules.

#### Performance and Resources: 6 to 10

Mapped from C4 Performance and resource efficiency (6; gate: `bench-publish.yml` smoke, no threshold).

**Strong.** Fast enqueue into a 65,536-slot ring buffer with formatting deferred to the flusher.

**Blockers.**

- Formatting on the producer (F22); two syscalls per record and a 5 ms idle park (F24).
- Fixed buffer capacity (F23), per-event span cloning (F25), exporter reconnects per batch (F26).
- No reproducible benchmark against named competitors and no regression gate (F27).

**Plan blind spots.** None recorded by the previous plan.

**The 10/10 bar.** (1) Producer path: no formatting and at most one allocation per non-static attribute; measured with a counting allocator. (2) Flusher: one `write` per drained batch (up to 64 records). (3) Published, reproducible numbers on one machine, against tracing-appender non-blocking, fastrace, logforth and spdlog-rs: p50, p99 and p999 per call (1 and 8 producers), end-to-end drain time to a file, drop rate at a sustained rate, RSS. (4) No regression over 5% on any tracked benchmark between releases. (5) Idle CPU: the flusher does not wake more than 10 times a second when nothing is logged. **Gate:** `bench-publish.yml` runs the suite on a fixed runner class and fails on a regression past the threshold; `docs/BENCHMARKS.md` is generated from its output.

#### Security and Supply Chain: 8 to 10

Mapped from C5 Security and hardening (7, was 5 before 0.0.21; gate: CodeQL, `security / Rust Security Audit`, `cargo-deny`, required) and C6 Supply chain and release integrity (8; gate: `cargo-vet` runs, not required; Scorecard workflow). Rounded mean of 7.5.

**Strong.** 0.0.21 fixed the MCP read, renderer and OTLP injections and creates files `0640`; signed images with SBOM since 0.0.21; OpenSSF Scorecard 8.4; actions pinned by SHA.

**Blockers.**

- F1 (rlg-mcp root not required), F2 (no token on non-loopback binds), F5 (symlinks followed, unbounded retention), F31 (no TLS).
- 170 cargo-vet exemptions (F36); the provenance file is not on the release (F35).

**Plan blind spots.** It said releases carry no provenance; they are attested, but the file is not on the release (F35).

**The 10/10 bar.** [C5] (1) No input can forge a record or a field in any format or sink (fuzzed). (2) rlg-mcp reads only under an explicit root, with size, line, file and time limits; non-loopback binds require a token. (3) Network clients validate every byte they put on the wire; TLS is available behind a feature. (The earlier condition "refuse credentials over plaintext to non-local hosts" was dropped on 2026-11-28: it cannot tell a Compose service or DaemonSet address from a remote one before DNS; P2.3 [WP-X1] is the fix.) (4) Files are created `0640` with `O_NOFOLLOW`; rotation never overwrites an archive; retention is bounded. (5) Redaction can be enforced engine-wide and covers the common secret and PII classes plus key-based rules. (6) `SECURITY.md` is current; the threat model (`docs/THREAT-MODEL.md`) names every trust boundary. [C6] (7) Every release artifact, the container images and the crates have Sigstore signatures and SLSA build provenance attached to the GitHub release (Scorecard Signed-Releases 10 requires the provenance files on the release). (8) SBOM (CycloneDX) for binaries and images. (9) Every tool downloaded in CI is pinned by version and digest. (10) cargo-vet exemptions shrink every release (target: under 40, all network and parsing crates audited or imported from trusted audit sets). (11) OpenSSF Best Practices: Silver, then Gold when the ceilings below allow. **Gate:** fuzz targets for every parser and renderer in `fuzz-smoke.yml`, required; CodeQL and Scorecard with zero open alerts; `cargo deny` with `yanked = "deny"`; Scorecard in CI with a minimum per check; `cargo vet` with a committed exemption count that can only shrink, as a required check.

#### Verification and Reliability: 5 to 10

Mapped from C3 Reliability and delivery guarantees (3; gate: none, `reliability` suite planned) and C9 Verification depth (6; gate: Loom, Kani, Miri, Fuzz Smoke, not required). Rounded mean of 4.5.

**Strong.** Miri, loom, Kani and 5 fuzz targets run on `main`.

**Blockers.**

- Loss is counted but not public, and the overflow policy is fixed (F15); terminal shutdown and invisible flusher panic (F18).
- loom and Kani test models, not the real queue, and none of the verification jobs is required (F28); no fuzz target for `Root::resolve`, the journald encoder or the OTLP endpoint parser (F3).

**Plan blind spots.** None recorded by the previous plan.

**The 10/10 bar.** [C3] (1) `accepted == written + dropped + pending` holds at all times and is observable through `ENGINE.stats()`. (2) The overflow policy is chosen by the user (`DropNewest` default, `DropOldest`, `Block { timeout }`), documented with its cost. (3) `flush(timeout)` drains without stopping the engine; shutdown counts late records; `log::Log::flush` is real. (4) A flusher panic is caught, counted and the flusher restarted; a failed sink write is counted, never silent. (5) Exit paths are documented: what `FlushGuard`, `process::exit`, `panic = "abort"` and signals lose, and how to avoid it. [C9] (6) loom runs the real `ShardedQueue` and the real park/wake handshake, not a model. (7) Kani proves the overflow accounting invariant and the timestamp and severity mappings. (8) Fuzz targets cover every renderer, every parser, the journald encoder, the OTLP endpoint parser and the MCP path guard. (9) Property tests: render then parse is the identity for every format with a reader. (10) Coverage tests are replaced by behaviour tests with assertions; line coverage stays at or above 90% with no test that asserts nothing. **Gate:** a `reliability` test suite (saturation, kill-the-flusher, failing sink, shutdown race under loom), required in CI; loom, Kani, Miri and fuzz-smoke required on `main`; a lint (`scripts/check-assertions.py`) that fails on a test function with no assertion.

#### Product, DX and Observability: 6 to 10

Mapped from C7 Observability (5; gate: none), C8 Developer experience and documentation (6, was 5 before 0.0.22; gate: `Docs lint, manual and links`, `Docs build (nightly, docsrs)`, required) and C10 Operations and packaging (6; gate: `make install (DESTDIR stage)`, `Reproducible crate packages`, required). Rounded mean of 5.7.

**Strong.** Span context and OTLP spans; 0.0.22 checked every README and guide against the code; signed releases, distroless image, rotation.

**Blockers.**

- No engine metrics, no `eventName` (F29).
- Default sink journald or os_log (F17); incomplete satellites not labelled (F33); docs drift (F34).
- PKGBUILD checksums and external-rotation reopen missing (F35).

**Plan blind spots.** It carried documentation defects that 0.0.22 had already fixed (F17, F34).

**The 10/10 bar.** [C7] (1) Logs, traces and engine metrics leave through OTLP from one configuration, without the OpenTelemetry SDK. (2) Log records carry trace context on every path, and `EventName` for event-style records (OpenTelemetry's replacement for span events). (3) The engine exports its own metrics: accepted, written, dropped, write errors, queue depth, flusher restarts. (4) Resource attributes (`service.name`, `service.version`, `deployment.environment.name`, host) are configurable and follow semantic conventions. [C8] (5) `rlg::init()` with no arguments prints readable output to stdout on every OS, honouring `RUST_LOG` per target. (6) Every public item has a compiling doc example (no `ignore`; `no_run` only where it needs a network or a socket). (7) Every claim in the READMEs and docs is backed by a test or a benchmark, and a docs check fails on version or feature drift. (8) Each satellite is either complete or labelled experimental in its README, Cargo description and docs.rs page. (9) Error messages name the cause and the fix (`RlgError` help text extended to `InitError`, config and sink errors). [C10] (10) File output rotates by size, time or date with retention, and survives external rotation (reopen on `SIGHUP` or inode change). (11) Packages (PKGBUILD, Debian, Nix, container) are reproducible, checksummed and install every binary. (12) Container images are signed, carry an SBOM and run as non-root with a read-only root filesystem. (13) A runbook (`docs/how-to/operate.md`) covers sizing the buffer, reading the metrics, journald limits and upgrades. **Gate:** the conformance job also checks metrics and resource attributes; `cargo test --doc` with a count of `ignore` blocks that can only fall to zero; `scripts/check-doc-versions.sh` extended to feature tables; link and lint checks (required); the existing `make install` and reproducible-package jobs, plus an image signature and SBOM check in `release.yml`.

### Repository Standard

| # | Category | Score | Evidence | Gate That Holds It |
| --- | --- | --- | --- | --- |
| C1 | Identity and README [R1] | 8 | Every template section present (`README.md` headings, including "When not to use rlg", Security, Stability guarantees); the README template check runs but is not required | `README template and install snippets` (not required) |
| C2 | Documentation [R2] | 8 | `docs/` root, mdBook manual (`book.toml`, `docs/SUMMARY.md`), `DEVELOPMENT.md`, `docs/ARCHITECTURE.md`, 15 ADRs, 3 migration guides, link check required; drift in F34 | `Docs lint, manual and links` (required) |
| C3 | Build and Install UX [R3] | 9 | `Makefile`, `GNUmakefile` with `PREFIX`/`DESTDIR`, manpages and completions generated from the binaries, staged install and uninstall checked | `make install (DESTDIR stage)` (required) |
| C4 | Releases and Pre-built Binaries [R4] | 8 | Tag-triggered release, `rlg 0.0.23` title, SHA256SUMS, signed SBOMs and attested archives; the provenance file is not attached, no linux-gnu archives (F35); the M2 breaks are not announced (F38) | `release.yml` (not a required check) |
| C5 | Packaging and Distribution [R5] | 6 | `pkg/` (`docker/`, `VERIFY.md`), `debian/`, `PKGBUILD`, `flake.nix`, `docs/packaging.md`; PKGBUILD checksums missing (F35); no distro submission recorded | `Reproducible crate packages` (required) |
| C6 | Quality Gates in CI [R6] | 8 | 17 required checks including MSRV, Windows, coverage, complexity; loom, Kani, Miri, fuzz and semver-checks run but are not required (F28, F37) | Ruleset on `main` |
| C7 | Supply Chain and Security [R7] | 7 | `SECURITY.md`, `KEYS.asc`, REUSE linted, actions pinned by SHA, dependency baseline gate, Scorecard 8.4; 170 vet exemptions (F36) | `cargo-deny`, `security / Dependency Review` (required) |
| C8 | Community and Governance [R8] | 8 | CODE_OF_CONDUCT, CONTRIBUTING, GOVERNANCE, SUPPORT, AGENTS, CITATION.cff, issue and PR templates, `.editorconfig`, pre-commit, devcontainer boot check; Contributors 0 (ceilings below) | `Dev container boots to make` (required) |
| | **Average** | **7.8** | Scored by Claude on 2026-12-30 at `9422375` | |

**The 10/10 bar.** The bar for each category is its checklist in `REPO-STANDARD.md`, with every item enforced. The gaps between today's score and 10:

1. C1 [R1]: the README template check becomes a required check.
2. C2 [R2]: F34 closed; every docs claim linked to its test (P2.6 [WP-D2]).
3. C3 [R3]: nothing beyond keeping the required `make install` job; 10 once a packager confirms the install tree (Inferred).
4. C4 [R4]: SLSA provenance and per-archive Sigstore bundles on every release; linux-gnu archives; `release.yml` dry run before new machinery; F38 closed (P2.7 [WP-K1], P0.7 [WP-G1]).
5. C5 [R5]: PKGBUILD checksums; one distro submission filed; Repology badge once two distros track it (P2.7 [WP-K1]).
6. C6 [R6]: Loom, Kani, Miri, Fuzz Smoke and semver-checks required (P1.15 [WP-V1], P1.17 [WP-Q2]).
7. C7 [R7]: vet exemptions under 40 with a shrink-only gate; Scorecard 9 or more, capped by the ceilings below (P1.16 [WP-Q1]).
8. C8 [R8]: a CI-checked family table of which repository has what (rlg and rustlogs.github.io).

**Gate:** the `main` ruleset's required checks, listed in section 11.

### Score History

| Date | Engineering | Repository | Change and Reason |
| --- | --- | --- | --- |
| 2026-12-30 | 6.0 | 7.8 | Re-scored at `9422375`. Security 7 to 8: the 0.0.21 fixes were never credited. Product 5 to 6: the 0.0.22 documentation pass. C4 7 to 8: archives are attested, which plan 6 missed. No category rose because of new code since plan 6 |
| 2026-12-09 | 5.6 | 7.6 | Reformatted, not re-scored: rounded mean of C1 and C2 (4.5) to Architecture 5, C4 to Performance 6, rounded mean of C5 and C6 (6.5) to Security 7, rounded mean of C3 and C9 (4.5) to Verification 5, rounded mean of C7, C8 and C10 (5.3) to Product 5; R1 to R8 carried over unchanged as C1 to C8 |
| 2026-11-29 | 5.3 | 7.6 | First scoring of R1 to R8 at `a261ef6`; C1 to C10 (ten old categories) carried from the audit unchanged, not re-scored (D10) |
| 2026-11-27 | 5.3 | n/a | First scoring of C1 to C10 (ten old categories), the audit of 0.0.20 at `1f95916` |

### Ceilings Code Cannot Lift

| Item | Today | Ceiling Now | What Lifts It |
| --- | --- | --- | --- |
| Scorecard Code-Review | 0 (2026-12-29) | 0 with one maintainer | A second maintainer approving pull requests (D4: not before 0.0.30) |
| Scorecard Branch-Protection | 4 (2026-12-29; 3 at the audit) | 4 to 5 | Required approvals, possible only with a second reviewer |
| Scorecard Contributors | 0 (2026-12-29) | 0 | Contributors from at least three organisations |
| OpenSSF Best Practices | Passing (Scorecard CII-Best-Practices 5, 2026-12-29) | Silver | Gold needs two unassociated significant contributors |

Scorecard alerts #6 (Branch-Protection) and #76 (Code-Review) were dismissed as "won't fix" on 2026-11-27 for this reason; D4 keeps them so until after 0.0.30.

## 6. Findings

Every row was checked against `9422375` on 2026-12-30: "Read" means the code says so, "Verified" that a command or the 2026-11-27 reproduction shows it. Old category IDs are in brackets.

| ID | Severity | Category | Finding | Evidence | Provenance | Fixed By |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | High | Security and Supply Chain [C5] | rlg-mcp started without `--root` reads under the current directory (warning only) | `DEPRECATIONS.md` row, removal no earlier than 2027-02-26 | Read | P0.1 [WP-S1] |
| F2 | Medium | Security and Supply Chain [C5] | rlg-mcp binds off loopback with a warning but no token | `crates/rlg-mcp/src/main.rs` warns when `binds_beyond_loopback`; no token option | Read | P2.4 [WP-X2] |
| F3 | Medium | Verification and Reliability [C9] | No fuzz target for `Root::resolve`, the journald encoder or the OTLP endpoint parser; the 5 targets are `parse_record`, `log_format_from_str`, `config_load`, `render_one_line`, `redact_scrub` | `fuzz/Cargo.toml:19-47` | Verified | P1.15 [WP-V1] |
| F4 | Low | Security and Supply Chain [C5] | No advisory exists for rlg-mcp up to 0.0.20 reading any file | `gh api .../security-advisories` returns 0, 2026-12-30 | Verified | P0.1 [WP-S1] |
| F5 | Medium | Security and Supply Chain [C5] | Log files follow symlinks (no `O_NOFOLLOW`); no `max_files` or `max_total_bytes` retention | `grep O_NOFOLLOW crates/rlg/src` empty; `rotation.rs:143` sets only the mode | Verified | P0.4 [WP-S4] |
| F6 | Medium | Security and Supply Chain [C5] | `Config::save_to_file` serialises the loaded values, so an expanded secret reaches the file; `TryFrom<env::Vars>` reads unprefixed variables | `crates/rlg/src/config.rs:254`, `:449-453` | Read | P0.5 [WP-S5] |
| F7 | High | Architecture and Features [C1] | Every record gets two newlines: `writeln!` then the sink writes another `\n` | `crates/rlg/src/engine.rs:248`; `crates/rlg/src/sink.rs:222,226,247` | Verified | P0.8 [WP-C1] |
| F8 | High | Architecture and Features [C1] | OTLP log records are off-spec: ISO time, attributes as a map, rlg's severity scale (WARN is 7), empty ids; rlg-otlp hard-codes `service.name` | `crates/rlg-core/src/record/json.rs:303`; `record/tests.rs:67`; `crates/rlg-otlp/src/lib.rs:377` | Verified | P0.9 [WP-C2] |
| F9 | High | Architecture and Features [C1] | `Log::build` hard-codes `LogFormat::MCP`, so `init(JSON)` then `Log::info().fire()` prints MCP | `crates/rlg/src/log.rs:163` | Verified | P0.10 [WP-C3] |
| F10 | Medium | Architecture and Features [C1] | `caller` is rlg's own line on the `log`, `RlgSubscriber` and tower paths; `RlgLayer` is correct | `crates/rlg/src/logger.rs:84`, `crates/rlg/src/tracing.rs:92`, `crates/rlg-tower/src/lib.rs:300` | Verified | P0.11 [WP-C4] |
| F11 | High | Architecture and Features [C1] | Formats off their specs: invented ELF and W3C, MCP uses `notifications/log`, CEF header misassigned, GELF timestamp a string, Apache level in the status slot, logfmt escapes neither `\` nor newlines | `crates/rlg-core/src/format.rs:21-24`; `record/json.rs:265` | Verified | P0.12 [WP-C5] |
| F12 | Medium | Architecture and Features [C1] | journald gets no structured fields (`CODE_FILE`, `CODE_LINE`, `RLG_COMPONENT`, `TRACE_ID`) and large datagrams fail silently | `grep CODE_FILE crates/rlg/src/sink` empty | Verified | P0.13 [WP-C6] |
| F13 | Low | Architecture and Features [C1] | `SpanExporter::flush` sends on a bounded channel before its timeout starts; `NONE` and `DISABLED` sort just above `ALL` (1 and 2), so as a threshold they let almost everything through; `RUST_LOG=off` is ignored; two sinks read the environment per record | `crates/rlg-otlp/src/spans.rs:113`, `crates/rlg-core/src/level.rs:147-149`, `crates/rlg/src/init.rs:69-91`, `crates/rlg/src/sink.rs:263` | Read | P0.14 [WP-C7] |
| F14 | High | Architecture and Features [C2] | Sinks are a closed enum, so rotation, capture, OTLP and fan-out cannot plug in | `crates/rlg/src/sink.rs:48` | Verified | P1.1 [WP-A1] |
| F15 | High | Verification and Reliability [C3] | Lost records are counted only in `TuiMetrics`: no public snapshot, no count of failed writes, and a fixed policy (`DropOldest`) that frees evicted records on the producer | `crates/rlg/src/engine.rs:129-143`, `crates/rlg/src/sharded_queue.rs:115-134` | Read | P1.2 [WP-R1] |
| F16 | Medium | Architecture and Features [C2] | Internals are public and enums exhaustive: `LogEvent` fields, `LogFormat`, `LogLevel`, `PlatformSink` (with a feature-dependent variant), `FastSerializer` | `engine.rs:44-55`; no `#[non_exhaustive]` in `crates/rlg-core/src` | Verified | P1.3 [WP-Q3] |
| F17 | Medium | Product, DX and Observability [C8] | The default sink is journald on Linux and os_log on macOS, which surprises first-run users | `crates/rlg/src/sink.rs:177-197` | Read | P1.4 [WP-D1] |
| F18 | High | Verification and Reliability [C3] | No flush without shutdown (`RlgLogger::flush` is empty); shutdown is terminal; a flusher panic is invisible; exit paths lose records undocumented | `crates/rlg/src/engine.rs:379-390`, `crates/rlg/src/logger.rs:87-89`; no `catch_unwind` in `crates/` | Read | P1.5 [WP-R2] |
| F19 | High | Architecture and Features [C2] | `apply_config` sets only the level; `from_config`, `RotatingFile` and hot-reload reach nothing | `crates/rlg/src/engine.rs:371-373` | Verified | P1.6 [WP-A2] |
| F20 | Medium | Architecture and Features [C2] | `RUST_LOG` is flattened to one level; no per-target directives | `crates/rlg/src/init.rs:69-91`: the most permissive directive wins for every target | Read | P1.7 [WP-A3] |
| F21 | Low | Product, DX and Observability [C8] | `init()` does not install `RlgLayer`, so span context needs hand-built setup | `crates/rlg/src/init.rs:200` installs `RlgSubscriber` | Read | P1.8 [WP-A4] |
| F22 | Medium | Performance and Resources [C4] | The producer formats an ISO timestamp, copies the description and runs `serde_json::to_value` per attribute | `crates/rlg/src/log.rs:156-166`, `:185` | Read | P1.9 [WP-P1] |
| F23 | Low | Performance and Resources [C4] | Buffer capacity is fixed at 65,536; `LogEvent` size untracked | `crates/rlg/src/engine.rs:33` | Read | P1.10 [WP-P2] |
| F24 | Medium | Performance and Resources [C4] | Two syscalls per record, a 5 ms park when idle, and shard draining biased to the first shard | `crates/rlg/src/engine.rs:212`, `crates/rlg/src/sink.rs:222-247`, `crates/rlg/src/sharded_queue.rs:146-153` | Read | P1.11 [WP-P3] |
| F25 | Medium | Performance and Resources [C4] | `RlgLayer` clones span maps per event | `crates/rlg/src/tracing/layer.rs:149-150` | Read | P1.12 [WP-P4] |
| F26 | Medium | Performance and Resources [C4] | The exporter closes the connection after every batch and builds `serde_json::Value` trees | `crates/rlg-otlp/src/http.rs:195` | Read | P1.13 [WP-P5] |
| F27 | Medium | Performance and Resources [C4] | The benchmark compares rlg with `tracing` and an empty `log` only, on the calling thread; no named competitor, drain time or regression gate | `docs/BENCHMARKS.md`, `crates/rlg/benches/competitive_bench.rs`; no threshold in `bench-publish.yml` | Read | P1.14 [WP-B1] |
| F28 | High | Verification and Reliability [C9] | loom checks a `Mutex<Vec>` model and the Kani proofs cover level numbers and id counters, not the real `ShardedQueue`; Loom, Kani, Miri and Fuzz Smoke are not required checks; `tests/test_coverage_*.rs` (3 files) assert little | `crates/rlg/tests/loom_engine.rs:35`, `crates/rlg/src/kani_proofs.rs`; ruleset required-check list; `ls crates/rlg/tests` | Verified | P1.15 [WP-V1] |
| F29 | Medium | Product, DX and Observability [C7] | No engine metrics, OTLP log export is manual, no `eventName` | No `eventName` in `crates/`; no metrics exporter in `crates/rlg-otlp/src` | Read | P2.1 [WP-O1] |
| F30 | Medium | Security and Supply Chain [C5] | Redaction is opt-in per tracing layer and covers six patterns (card, JWT, bearer, email, IPv4, AWS key id); no key-based rule | `crates/rlg-redact/src/lib.rs:63-81`, `:257` | Read | P2.2 [WP-O2] |
| F31 | Medium | Security and Supply Chain [C5] | rlg-otlp has no TLS, so credentials to a remote collector travel in plaintext | 0.0.21 notes on WP-S3 | Read | P2.3 [WP-X1] |
| F32 | Low | Product, DX and Observability [C7] | rlg-mcp emits no MCP semantic conventions and accepts a 16 MiB stdin line; `rlg-cli` reads only the JSON record shape | `crates/rlg-mcp/src/transport/bounded_lines.rs:20`, `crates/rlg-cli/README.md` | Read | P2.4 [WP-X2] |
| F33 | Medium | Product, DX and Observability [C8] | `uring` writes synchronously, rlg-ebpf attaches no eBPF program, rlg-wasm has no WASI component and rlg-test cannot capture the engine; none is labelled experimental | `crates/rlg/src/sink.rs:237-245`, `crates/{rlg-ebpf,rlg-wasm,rlg-test}/Cargo.toml` | Read | P2.5 [WP-X4] |
| F34 | Medium | Product, DX and Observability [C8] | No runbook (`docs/how-to/operate.md`), one `ignore` doc block, `InitError` has no help text, `docs/COMPARISON.md` predates span context | `crates/rlg-tower/src/lib.rs:14`, `crates/rlg/src/init.rs:101-126`, `docs/COMPARISON.md:13` | Read | P2.6 [WP-D2] |
| F35 | Medium | Product, DX and Observability [C10] | PKGBUILD skips checksums and installs only `rlg`; the build provenance is attested but not attached to the release (Signed-Releases 8); no linux-gnu archives; the file sink does not reopen after external rotation | `PKGBUILD:12`; `gh release view v0.0.23`; `.github/workflows/release.yml:383`; Scorecard 2026-12-29 | Verified | P2.7 [WP-K1] |
| F36 | Medium | Security and Supply Chain [C6] | 170 cargo-vet exemptions and no gate that stops the count growing | `supply-chain/config.toml`; no `scripts/vet-exemptions.txt` | Verified | P1.16 [WP-Q1] |
| F37 | Low | Architecture and Features [C2] | `rlg` dev-depends on `rlg-cli` (a cycle); no `public-api` snapshot; the C2 gate says `cargo semver-checks` is "already required" but it is not a required check | `crates/rlg/Cargo.toml:114`; ruleset required-check list, 2026-12-30 | Verified | P1.17 [WP-Q2] |
| F38 | High | Releases and Pre-built Binaries [R4] | None of the M2 breaks are in `DEPRECATIONS.md`, but `docs/POLICIES.md:39-52` lets a break ship only 90 days and one release after its entry | `DEPRECATIONS.md` has one row (`--root`) | Verified | P0.7 [WP-G1] |
| F39 | Low | Supply Chain and Security [R7] | Wrong premise: the 0.0.21 notes say the `main` ruleset was "not made yet"; a ruleset with signed commits, PRs and 17 required checks and no bypass actors has been active since 2026-06-20 | `gh api repos/.../rulesets` | Verified | P0.6 [WP-S6] |
| F40 | Low | Product, DX and Observability [C8] | The README demo was served from raw.githubusercontent.com, against the portfolio rule that images come only from cloudcdn.pro | `README.md:25` at `9422375` | Verified | P0.15 |
| F41 | Medium | Product, DX and Observability [C8] | The repository carried plan 3 while the page showed plan 6, so contributors read a plan that was no longer followed | `docs/IMPLEMENTATION-PLAN.md` at `9422375` | Verified | P0.15 |

## 7. The Plan

Every item is marked Kept, Modified, Added or Cut against plan 6. Each phase is shippable on its own. Old work-package IDs are kept in brackets. M2 to M9 each moved one release later, because 0.0.24 is a maintenance release.

Every item follows `AGENTS.md`: work lands on `feat/v<next>` and reaches `main` through one release PR; commits are signed with an `Assisted-by:` trailer; a bug fix starts with a test seen to fail; complexity ceilings (cyclomatic 10, cognitive 15, Halstead 30, 60 lines per function, 500 per file) hold for touched code; the hot path (`ingest()`) takes no lock and does no formatting; decisions that will be questioned get an ADR. Owner is Sebastien Rousseau for every item. Effort is an Inferred estimate (S under 2 days, M 2 to 5, L over 5). Every break carries a `DEPRECATIONS.md` entry under D12, subject to D7.

### P0: Critical Fixes and Live Obligations (0.0.21 to 0.0.25)

M1 (0.0.21), security release, nothing breaks: shipped 2026-11-28 in PR #253, tag v0.0.21. A lean release with no API change; parts that would have broken callers moved to 0.0.25. The WP-S2 escapers shipped here, so P0.12 [WP-C5] builds on them instead of a parallel fork. M2 (0.0.25), correct output and the one API reset: the first of two planned breaking releases. Every caller-facing change that can land together does: the output fixes, the `Sink` trait, the overflow policy, the API reset, the format cuts, the stdout default, and the M1 residuals (P0.4 [WP-S4], P0.5 [WP-S5], and the P2.4 [WP-X2] token under D8). Upgrade notes cover all of them in one place. It reaches `main` through one release PR, built as a series of reviewed commits on `feat/v0.0.25`. When the breaking items may ship depends on D7.

| Item | Mark | State | Change | Done When |
| --- | --- | --- | --- | --- |
| P0.1 rlg-mcp reads only under a root [WP-S1] | Kept | Partial | Canonical root, read limits, one refusal message, non-loopback warning (shipped); `--root` required from 2027-02-26; `mcp_root` fuzz target; advisory text (D9) | `rlg-mcp` with no root exits non-zero; `cargo fuzz run mcp_root -- -runs=100000` finds nothing. Evidence: PR #253, v0.0.21 |
| P0.2 No injection in any renderer [WP-S2] | Kept | Done | One escaping module for every text format | `cargo fuzz run render_one_line` is clean **Done 2026-11-28.** PR #253, tag v0.0.21; `crates/rlg-core/src/record/escape.rs` since 0.0.23 |
| P0.3 OTLP endpoint and credentials [WP-S3] | Kept | Done | Endpoint validation, DNS within the deadline, header decoding; plaintext-credential refusal dropped for P2.3 [WP-X1] | Request-line injection test passes **Done 2026-11-28.** PR #253 |
| P0.4 Files created safely, rotation without loss [WP-S4] | Kept | Partial | `0640`/`0750` modes, `O_EXCL` archives (shipped); `O_NOFOLLOW` and retention (0.0.25) | Symlink and retention tests pass on Linux and macOS CI. Evidence: PR #253 |
| P0.5 Secrets out of config and requests [WP-S5] | Kept | Partial | Hidden `env_vars`, validated trace headers (shipped); `save_to_file` and `RLG_` prefix (0.0.25) | Saved config keeps `${SECRET}`. Evidence: PR #253 |
| P0.6 CI and repository hardening [WP-S6] | Kept | Done | Pinned tools, `env:` interpolation, no persisted credentials, signed images, `deny.toml`, threat model | Scorecard Pinned-Dependencies, Dangerous-Workflow and Token-Permissions read 10 **Done 2026-11-28.** PR #253; ruleset active since 2026-06-20 (F39) |
| P0.7 Deprecation entries for the 0.0.25 break [WP-G1] | Kept | Blocked | One `DEPRECATIONS.md` row per break, `#[deprecated]` attributes, start-up warnings | `scripts/check-deprecations.py` passes on `feat/v0.0.25` |
| P0.8 One newline per record [WP-C1] | Kept | Next | `emit` uses `write!`; each sink adds its own framing | A JSON log file parses with `jq -c .` line by line |
| P0.9 Spec-conformant OTLP log records [WP-C2] | Kept | Next | Shared `otlp` module, OTLP severity scale, `Resource` builder | Snapshot test decodes with `opentelemetry-proto`; the collector accepts the records |
| P0.10 Builder settings reach every path [WP-C3] | Kept | Next | Engine-wide default format; `Log.format` becomes `Option` | `init(JSON)` then `Log::info().fire()` prints JSON on every path |
| P0.11 `caller` correct on every path [WP-C4] | Kept | Next | `log`, `tracing` and tower paths set the real caller | `log::info!` gives the test file and line |
| P0.12 Formats follow their specs or go [WP-C5] | Kept | Next | Per D3: remove ELF and W3C, fix CLF, Combined, CEF, GELF, ECS, logfmt, MCP | Every kept format has a snapshot test against a spec example |
| P0.13 journald native protocol [WP-C6] | Kept | Partial | Binary framing and `SYSLOG_IDENTIFIER` (shipped 0.0.21); structured fields and memfd fallback | The 300 KiB memfd test and `TRACE_ID` test pass on Linux CI. Evidence: `crates/rlg/src/sink/journal.rs:47` |
| P0.14 Small correctness fixes [WP-C7] | Kept | Next | Bounded flush, environment read once, `LogLevel` order, `RUST_LOG=off` | The three tests pass |
| P0.15 Maintenance release 0.0.24 | Added | Next | Six audited updates, pinned pipelines named by release, the demo image on cloudcdn.pro, this plan in the repository | `gh release view v0.0.24` shows the release; `check_plan.py` passes; the README demo answers 200 from cloudcdn.pro |

### P1: Core Architecture and Performance (0.0.25 to 0.0.30, 0.0.34, 0.0.35)

M2 (0.0.25) carries P1.1 [WP-A1], P1.2 [WP-R1], P1.3 [WP-Q3] and P1.4 [WP-D1]. M3 (0.0.26), lifecycle and config: non-breaking in signatures; configs that relied on being ignored start to apply, which the CHANGELOG and a migration note call out. M4 (0.0.27), filters and one tracing path: non-breaking; `RlgSubscriber` is deprecated here and removed in the first planned break at least 90 days later. M5 (0.0.28), producer-path performance: the second and last planned breaking release: `Log` changes shape, and `RlgSubscriber` is removed; its entries go into `DEPRECATIONS.md` at least 90 days ahead. M6 (0.0.29), flusher, layer and exporter performance: non-breaking; internal performance work measured by P1.14 [WP-B1]'s harness. M7 (0.0.30), measured and verified: non-breaking; turns the performance and concurrency claims into gates; D4's revisit of a second maintainer falls after it. P1.16 [WP-Q1] and P1.17 [WP-Q2] ship in M9 (0.0.34, 0.0.35) but belong to this phase.

| Item | Mark | State | Change | Done When |
| --- | --- | --- | --- | --- |
| P1.1 `Sink` trait and fan-out [WP-A1] | Kept | Next | Sinks become a trait; `Fanout`; `CaptureSink` in rlg-test | Every built-in sink implements `Sink`; the reliability suite runs against each |
| P1.2 Stats and an overflow policy [WP-R1] | Modified | Next | `EngineStats`, `OverflowPolicy`, `DropNewest` default | The saturation test passes for all three policies; the `reliability` suite is required |
| P1.3 One API reset [WP-Q3] (moved forward from WP-Q2) | Kept | Next | Private `LogEvent` fields, `#[non_exhaustive]`, internals hidden | The `public-api` snapshot is committed and the diff job is green |
| P1.4 Defaults that work on first run [WP-D1] | Kept | Next | Per D2: stdout default on every OS; `RLG_SINK` | The stdout test passes on Linux, macOS and Windows CI |
| P1.5 Flush, shutdown, panics, exit [WP-R2] | Kept | Open | `flush(timeout)`, counted late records, flusher restart, documented exit paths | Panic and flush tests pass; the shutdown race test passes under loom on the real queue |
| P1.6 Config drives the pipeline [WP-A2] | Kept | Open | `ENGINE.apply(&Config)` builds a `Fanout`; hot-reload applies it | The rotation-from-config test passes; hot-reload changes the level without restarting the flusher |
| P1.7 Per-target filtering [WP-A3] | Kept | Open | `RUST_LOG` directive table in an `ArcSwap`; per-layer filtering | The directive test passes; a bench shows no lock in `ingest()` |
| P1.8 `init()` installs `RlgLayer` [WP-A4] | Kept | Open | `init()` installs `registry().with(RlgLayer)`; `RlgSubscriber` deprecated | A `tracing::info!` in a span carries its trace id with only `rlg::init()` |
| P1.9 No formatting on the producer [WP-P1] | Kept | Open | `Timestamp(u64)`, `Cow` description, `SmallVec` attributes, `Value` enum | The counting-allocator test passes in CI |
| P1.10 Buffer sizing and memory [WP-P2] | Kept | Open | Configurable capacity; `LogEvent` size assertion | The capacity test passes and the const assertion compiles |
| P1.11 Batch writes [WP-P3] | Kept | Open | One `write_all` per batch; park without the 5 ms timeout; round-robin shards | At most one `write` per 64 records; at most 10 idle wake-ups per second |
| P1.12 `RlgLayer` without per-event cloning [WP-P4] | Kept | Open | `Arc` span snapshots; scrub moves to the flusher | At most one allocation per event in the nested-span bench |
| P1.13 Exporter efficiency [WP-P5] | Kept | Open | Keep-alive, cached endpoint, scheduled retries, streaming encoder | One TCP connection serves 100 batches |
| P1.14 A reproducible benchmark suite [WP-B1] | Kept | Open | criterion and `hdrhistogram` suite against named competitors | `docs/BENCHMARKS.md` regenerated by the workflow; the gate fails on a regression over 5% |
| P1.15 Verification that tests the real code [WP-V1] | Kept | Open | loom on the real queue, Kani proofs, three new fuzz targets, property tests, required jobs | The four jobs are required; `check-assertions.py` passes; 8 fuzz targets run per PR |
| P1.16 cargo-vet burn-down [WP-Q1] | Kept | Open | Import audit sets, audit network and parsing crates, shrink-only count | Under 40 exemptions and `cargo-vet` required |
| P1.17 Architecture debt [WP-Q2] | Kept | Open | Break the `rlg` to `rlg-cli` dev cycle; `public-api` and semver-checks required | `cargo tree -p rlg -e dev \| grep rlg-cli` is empty and both checks are required |

### P2: Differentiators Backed by Research (0.0.31 to 0.0.34)

M8 (0.0.31 to 0.0.32), observability that leads: non-breaking; all three OTLP signals from one configuration. M9 (0.0.33 to 0.0.35), differentiators and finish: non-breaking; closes the security, supply-chain, documentation and packaging categories to their bars.

| Item | Mark | State | Change | Done When |
| --- | --- | --- | --- | --- |
| P2.1 OTLP logs and metrics from the engine [WP-O1] | Kept | Open | `OtlpSink`, trace context on every path, `eventName`, `MetricsExporter`, `install_from_env()` | The conformance job checks all three signals |
| P2.2 Redaction enforced engine-wide [WP-O2] | Kept | Open | `ENGINE.set_scrub`; `secrets()` and `pii()` packs; key-based rules | Pattern tests pass; `redact_scrub` covers the new packs |
| P2.3 TLS behind a feature [WP-X1] | Kept | Open | `tls` feature in rlg-otlp using `rustls` | The `https://` test passes; `cargo hack check --each-feature` covers `tls` |
| P2.4 rlg-mcp for agents [WP-X2] | Modified | Open | Bearer token for remote binds, MCP semantic conventions, `parse_record` for every format | 401 without the token, 200 with it; `parse_record` round-trips every kept format |
| P2.5 Finish or label every satellite [WP-X4] | Kept | Open | `uring`, rlg-ebpf, rlg-wasm, rlg-test finished or labelled experimental | Every satellite is complete or labelled; the docs check passes |
| P2.6 Documentation to match [WP-D2] | Modified | Open | `COMPARISON.md`, error help text, terminal escaping, runbook | The `ignore` count is 0 and the extended docs check passes |
| P2.7 Packaging [WP-K1] | Modified | Open | PKGBUILD checksums, SLSA provenance, per-archive bundles, linux-gnu archives, reopen on `SIGHUP` | Scorecard Signed-Releases 10; `makepkg --verifysource` passes; the reopen test passes |
| P2.8 Audit mode [WP-X3] | Cut | Dropped | `OverflowPolicy::Block` with a write-ahead, hash-chained `AuditFileSink` | Dropped by D1 (2026-11-27); see section 9 |
| P2.9 OAuth 2.1 for rlg-mcp [OAuth half of WP-X2] | Cut | Dropped | OAuth on the rlg-mcp HTTP transports | Dropped by D1 (2026-11-27); see section 9 |

### Item Detail

Every item that is not Cut has a block; the Done items (P0.2, P0.3, P0.6) keep theirs as the record of what shipped.

#### P0.1. rlg-mcp reads only under a root [WP-S1]

- **State:** Partial. PR #253: the root, read limits, one refusal message and the non-loopback warning shipped; left: `--root` required, the `Root::resolve` fuzz target, the advisory (D9).
- **Problem:** at the audit, `crates/rlg-mcp/src/ops.rs:26,48,68,97,104` opened any path or glob, `tail_log` kept every record and `tail_logs_glob` read whole files (Verified 2026-11-27). Today F1 (no root required) and F4 (no advisory) remain.
- **Change:** shipped: the `Root` type below. Limits: 64 MiB per file, 1 MiB per line (reusing `transport/bounded_lines.rs`), 1,000 files per glob, `n <= 10,000`, tail through a `VecDeque` ring. Left: in the first release on or after 2027-02-26, start-up without `--root` or `RLG_MCP_ROOT` exits with an error; add a `mcp_root` fuzz target; prepare the advisory text for the owner. Dropped: tool I/O in `spawn_blocking` with a 10 s timeout, because refusing non-regular files and capping every read removes the ways a tool could block. The bearer token moved to P2.4 [WP-X2] (D8).
- **Files:** `crates/rlg-mcp/src/ops.rs`, `crates/rlg-mcp/src/main.rs`, `fuzz/fuzz_targets/mcp_root.rs` (new), `fuzz/Cargo.toml`, `DEPRECATIONS.md`, `SECURITY.md`.
- **Interface:** `--root <dir>` or `RLG_MCP_ROOT` becomes required.
- **Test first:** `../`, absolute paths, symlinks out of the root, `/dev/zero`, a FIFO and a glob of `/**/*` each refused (shipped); new: start-up without a root returns a non-zero exit after the date.
- **Done when:** `rlg-mcp` with no root exits non-zero; `cargo fuzz run mcp_root -- -runs=100000` finds nothing; the advisory draft sits in `/tmp/rlg/` for the owner.
- **Gate:** the `mcp_root` target in `fuzz-smoke.yml`.
- **Breaking:** yes, for users who rely on the current-directory default; listed in `DEPRECATIONS.md` since 0.0.21 with removal no earlier than 2027-02-26.
- **Rollback:** restore the default root and warning in a patch release; no data affected.
- **Effort:** S · **Depends on:** D9 for the advisory · **Owner:** Sebastien Rousseau

```rust
pub struct Root(PathBuf); // canonical, from --root or RLG_MCP_ROOT

impl Root {
    pub fn resolve(&self, requested: &Path) -> Result<PathBuf, Refused> {
        let full = self.0.join(requested).canonicalize()
            .map_err(|_| Refused::NotFound)?;           // generic error
        if !full.starts_with(&self.0) { return Err(Refused::OutsideRoot); }
        let meta = std::fs::symlink_metadata(&full).map_err(|_| Refused::NotFound)?;
        if !meta.is_file() { return Err(Refused::NotARegularFile); }
        if meta.len() > MAX_FILE_BYTES { return Err(Refused::TooLarge); }
        Ok(full)
    }
}
```

```text
rlg-mcp --root /var/log/myapp     # required from the first release on or after 2027-02-26
```

#### P0.2. No injection in any renderer [WP-S2]

- **State:** Done. PR #253, tag v0.0.21; `crates/rlg-core/src/record/escape.rs` since 0.0.23; the `render_one_line` fuzz target in `fuzz-smoke.yml`.
- **Problem:** at the audit, text formats wrote control characters and their own delimiters raw, so input could forge records and fields (Verified 2026-11-27).
- **Change:** one escaping module used by every text format: C0 and C1 controls (including ESC) as `\u{..}` in text formats; XML entities; CEF rules; logfmt quoting when a value contains space, `=`, `"`, `\` or a control character; attribute keys restricted to `[A-Za-z0-9_.-]` (others percent-encoded). The journald binary framing from P0.13 [WP-C6] shipped with it, and the new fuzz target found a JSON defect (DEL and C1 left raw in attribute values), fixed in the same release.
- **Files:** `crates/rlg-core/src/record/escape.rs` (moved from `crates/rlg/src/log/escape.rs` in 0.0.23), `crates/rlg-core/src/record/{json,text}.rs`, `fuzz/fuzz_targets/render_one_line.rs`.
- **Interface:** none (output bytes change only for inputs that contained controls or delimiters).
- **Test first:** a fuzz target that renders random records in every format and asserts one record per line and no field the input did not contain (seen failing on the JSON DEL case).
- **Done when:** `cargo fuzz run render_one_line` is clean; done.
- **Gate:** Fuzz Smoke (runs on every PR; not required, F28).
- **Breaking:** output bytes changed for hostile inputs only; treated as a vulnerability fix under `docs/POLICIES.md:48-49`.
- **Rollback:** revert PR #253's escape commits; reopens injection, so not advised.
- **Effort:** M (spent) · **Depends on:** none · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P0.3. OTLP endpoint and credentials [WP-S3]

- **State:** Done. PR #253: endpoint validation, DNS within the deadline, header decoding; the plaintext-credential refusal is Dropped, replaced by P2.3 [WP-X1].
- **Problem:** at the audit, `rlg-otlp/src/http.rs:183` wrote the endpoint path into the request line unchecked, DNS ran outside the deadline (`blocking_http.rs:60`), and `OTEL_EXPORTER_OTLP_HEADERS` was not percent-decoded.
- **Change:** `Endpoint::parse` rejects bytes `<= 0x20`, `0x7f` and non-ASCII in host and path; DNS on a helper thread bounded by the timeout; header values percent-decoded per the OTel spec, malformed pairs reported as an error from `from_env`. Dropped: requiring `.allow_insecure_remote()` for headers to non-private addresses, because a Compose service or a DaemonSet address cannot be told from a remote one before DNS.
- **Files:** `crates/rlg-otlp/src/http.rs`, `crates/rlg-otlp/src/blocking_http.rs`, `crates/rlg-otlp/src/lib.rs`.
- **Interface:** `from_env` returns an error on malformed header pairs.
- **Test first:** `http://c:4318/v1 HTTP/1.1\r\nX: y` refused (seen failing at the audit).
- **Done when:** the test passes; done.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** none for valid endpoints.
- **Rollback:** revert the parser commit; reopens request-line injection.
- **Effort:** S (spent) · **Depends on:** none · **Owner:** Sebastien Rousseau

```rust
let exporter = rlg_otlp::SpanExporter::from_env()?; // Err on a malformed OTEL_EXPORTER_OTLP_HEADERS pair
```

#### P0.4. Files created safely, rotation without loss [WP-S4]

- **State:** Partial. PR #253: `0640`/`0750` modes, archive names with a sequence suffix created with `O_EXCL`, `Count(0)` rejected; left: `O_NOFOLLOW` and retention, moved to 0.0.25.
- **Problem:** F5: log files follow symlinks and retention is unbounded (`crates/rlg/src/rotation.rs:143` sets only the mode).
- **Change:** `custom_flags(O_NOFOLLOW | O_CLOEXEC)` on every log file; `max_files` and `max_total_bytes` retention, applied by the rotation path (lands with P1.6 [WP-A2]'s config wiring).
- **Files:** `crates/rlg/src/rotation.rs`, `crates/rlg/src/sink.rs`, `crates/rlg/src/config.rs`.
- **Interface:** two new config keys.
- **Test first:** a symlinked log target is refused with `ELOOP`; with `max_files = 2`, a third rotation deletes the oldest archive. Two rotations in the same second keep both archives (shipped).
- **Done when:** both tests pass on Linux and macOS in CI.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** yes: deliberate symlinked log paths stop working; needs a `DEPRECATIONS.md` row (D7, P0.7 [WP-G1]).
- **Rollback:** drop the flag in a patch release; retention deletes archives, so a rollback cannot restore deleted files.
- **Effort:** S · **Depends on:** P0.7 [WP-G1], P1.6 [WP-A2] (retention keys) · **Owner:** Sebastien Rousseau

```toml
[rotation]
max_files = 10
max_total_bytes = 104857600
```

#### P0.5. Secrets out of config and requests [WP-S5]

- **State:** Partial. PR #253: `env_vars` values hidden from `Debug` and `diff`; rlg-tower trace-header values validated against W3C and truncated; left: `save_to_file` and the `RLG_` prefix, moved to 0.0.25.
- **Problem:** F6: `Config::save_to_file` can write values expanded from `${NAME}`; `TryFrom<env::Vars>` reads unprefixed variables.
- **Change:** keep the unexpanded source string in a private field on `Config` and write that; `TryFrom<env::Vars>` reads only `RLG_`-prefixed variables. rlg-tower drops query strings from the logged path by default (Claimed shipped; confirm in the test).
- **Files:** `crates/rlg/src/config.rs`, `crates/rlg-tower/src/lib.rs`.
- **Interface:** environment config keys gain the `RLG_` prefix.
- **Test first:** load a config with `token = "${SECRET}"`, set `SECRET=x`, save, and assert the file contains `${SECRET}` and not `x`.
- **Done when:** the test passes; `grep -n 'env::vars' crates/rlg/src/config.rs` shows the prefix filter.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** yes: unprefixed environment configuration stops applying; needs a `DEPRECATIONS.md` row with a warning when an unprefixed key is seen (D7, P0.7 [WP-G1]).
- **Rollback:** accept both forms again in a patch release.
- **Effort:** S · **Depends on:** P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```text
RLG_LOG_LEVEL=debug   # was LOG_LEVEL=debug
```

#### P0.6. CI and repository hardening [WP-S6]

- **State:** Done. PR #253; ruleset on `main` active since 2026-06-20 with no bypass actors (F39).
- **Problem:** at the audit: `mcp-publisher` unpinned in `publish-mcp.yml`, workflow values interpolated into `run:`, checkouts kept credentials, unsigned images, no `.dockerignore`, `deny.toml` allowed yanked crates, `unsafe` sites undocumented, no threat model.
- **Change:** shipped: `mcp-publisher` pinned by version and SHA-256; workflow values passed to `run:` through `env:`; `persist-credentials: false` on every checkout; `workflow_dispatch` image pushes restricted to tags; images signed with cosign with `provenance: mode=max` and an SBOM; `.dockerignore`; `deny.toml` with `yanked = "deny"`, `unmaintained = "workspace"`; `SECURITY.md` supported versions checked by `scripts/check-doc-versions.sh` and every `unsafe` site (sink FFI, rlg-ebpf) documented; `docs/THREAT-MODEL.md` naming the trust boundaries (application input, config files, environment, network collector, MCP clients, log files read by tools). The ruleset item was already met (F39).
- **Files:** `.github/workflows/*.yml`, `deny.toml`, `.dockerignore`, `Dockerfile`, `SECURITY.md`, `docs/THREAT-MODEL.md`.
- **Interface:** none.
- **Test first:** Scorecard Pinned-Dependencies and Dangerous-Workflow below 10 at the audit; both 10 on 2026-11-29.
- **Done when:** Scorecard Pinned-Dependencies, Dangerous-Workflow and Token-Permissions read 10; done.
- **Gate:** OpenSSF Scorecard workflow; `cargo-deny` (required).
- **Breaking:** none.
- **Rollback:** revert the workflow commits; lowers Scorecard.
- **Effort:** M (spent) · **Depends on:** none · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P0.7. Deprecation entries for the 0.0.25 break [WP-G1]

- **State:** Blocked. by D7; F38, `DEPRECATIONS.md` has one row. New in plan 5.
- **Problem:** F38: `docs/POLICIES.md:38-49` requires every removal or contract change to be listed 90 days and one release ahead, and the output-stability rule (`:51-57`) makes format byte changes breaking; none of WP-C1, WP-C2, WP-C3, WP-C5, WP-A1, WP-Q3, WP-D1, WP-S4, WP-S5 or the WP-X2 token is listed.
- **Change:** per D7: add one `DEPRECATIONS.md` row per break with its replacement and a removal date; add `#[deprecated]` to `PlatformSink`, `LogFormat::ELF`, `LogFormat::W3C`, direct `LogEvent` field access and `RlgSubscriber`; print a one-time standard-error warning when the default sink resolves to journald or os_log and when unprefixed environment config is read; ship these in a non-breaking release (0.0.25: alone under option A, with the output fixes under option B).
- **Files:** `DEPRECATIONS.md`, `docs/POLICIES.md` (option B only), `crates/rlg-core/src/format.rs`, `crates/rlg/src/{sink,engine,config,init}.rs`, `CHANGELOG.md`.
- **Interface:** deprecation attributes only.
- **Test first:** a `scripts/check-deprecations.py` check that every item marked `Breaking` in the `[Unreleased]` CHANGELOG section has a `DEPRECATIONS.md` row whose date has passed; it fails today on the first breaking commit.
- **Done when:** the check passes on `feat/v0.0.25`; `cargo build` shows the deprecation warnings.
- **Gate:** the new check in the `Docs lint, manual and links` job (required).
- **Breaking:** none (warnings only).
- **Rollback:** remove the attributes and rows; no users affected.
- **Effort:** S · **Depends on:** D7 · **Owner:** Sebastien Rousseau

```rust
#[deprecated(since = "0.0.25", note = "use rlg::sink::StdoutSink and friends; removed no earlier than 90 days after 0.0.25")]
pub enum PlatformSink { /* unchanged */ }
```

#### P0.8. One newline per record [WP-C1]

- **State:** Next. F7 present at `9422375`.
- **Problem:** F7: `crates/rlg/src/engine.rs:248` formats with `writeln!`, then `crates/rlg/src/sink.rs:222,226,247` write another `\n`; journald got `MESSAGE=...\n\n` and a JSON log file reads `}\n\n{` (Verified 2026-11-27, re-read 2026-12-30).
- **Change:** `emit` formats with `write!`; each sink adds the framing it needs. `PlatformSink::File` wraps a `BufWriter` flushed when the queue drains and at shutdown.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/sink.rs`.
- **Interface:** none.
- **Test first:** `tests/test_set_sink.rs` reads the file back and asserts `written.matches('\n').count() == records` and no `"\n\n"`; fails today.
- **Done when:** the test passes; a JSON log file parses with `jq -c .` line by line.
- **Gate:** the test in `ci / Check & Test` (required); a fuzz target asserting framing for random payloads.
- **Breaking:** output bytes change (one fewer newline); under D7 option B a bug fix noted in the CHANGELOG, under A a `DEPRECATIONS.md` row.
- **Rollback:** revert the commit; restores the blank lines.
- **Effort:** S · **Depends on:** D7 · **Owner:** Sebastien Rousseau

```rust
let _ = write!(fmt_buf, "{}", event.log); // was writeln!
```

#### P0.9. Spec-conformant OTLP log records [WP-C2]

- **State:** Next. F8 present at `9422375`.
- **Problem:** F8: `crates/rlg-core/src/record/json.rs:303` writes `timeUnixNano` as ISO-8601; attributes are a JSON map; `severityNumber` uses rlg's scale (WARN is 7 in `record/tests.rs:67`); ids are `""`; `crates/rlg-otlp/src/lib.rs:377` hard-codes `service.name`.
- **Change:** a `crate::otlp` module shared by the renderer and rlg-otlp (the severity mapping below); a resource builder in rlg-otlp. Records carry the time as nanoseconds from P1.9 [WP-P1] (0.0.28); until then the renderer parses `Log::time` back to nanoseconds once. Keep that parser to one small function with its own tests, marked for deletion in P1.9 [WP-P1]. Attributes go through the same `AnyValue` encoder as `rlg-otlp/src/traces.rs`.
- **Files:** `crates/rlg-core/src/record/json.rs`, new `crates/rlg-core/src/otlp.rs` (or `crates/rlg/src/otlp.rs` if it needs `std`), `crates/rlg-otlp/src/lib.rs`, `crates/rlg-otlp/src/traces.rs`.
- **Interface:** both exporters take a `Resource`.
- **Test first:** a snapshot test that decodes the JSON with the `opentelemetry-proto` serde types (dev-dependency) and fails on today's output.
- **Done when:** the snapshot test passes and the `conformance` job's collector accepts the records.
- **Gate:** the `conformance` CI job, made required.
- **Breaking:** yes: output change; `serialise_batch` gains a `&Resource` parameter.
- **Rollback:** revert; consumers parsing the old shape keep working, spec consumers break again.
- **Effort:** M · **Depends on:** D7 · **Owner:** Sebastien Rousseau

```rust
/// OTLP SeverityNumber (logs data model, 1..=24).
pub const fn otlp_severity(level: LogLevel) -> u8 {
    match level {
        LogLevel::TRACE => 1,
        LogLevel::DEBUG | LogLevel::VERBOSE => 5,
        LogLevel::INFO => 9,
        LogLevel::WARN => 13,
        LogLevel::ERROR => 17,
        LogLevel::FATAL | LogLevel::CRITICAL => 21,
        _ => 0, // SEVERITY_NUMBER_UNSPECIFIED
    }
}
```

```rust
let resource = rlg_otlp::Resource::builder()
    .service_name("checkout")
    .service_version(env!("CARGO_PKG_VERSION"))
    .attribute("deployment.environment.name", "prod")
    .build();
```

#### P0.10. Builder settings reach every path [WP-C3]

- **State:** Next. F9 present at `9422375`.
- **Problem:** F9: `Log::build` hard-codes `LogFormat::MCP` (`crates/rlg/src/log.rs:163`); `RlgSubscriber::event` never sets a format; after `builder().format(JSON).init()`, `Log::info().fire()` prints an MCP envelope (Verified 2026-11-27). `rlg_time_it!` and `rlg_span!` force their own formats.
- **Change:** an engine-wide default format (`AtomicU8` in the engine, set by `init()`); `Log` carries `Option<LogFormat>`; the flusher resolves `None` to the default. Macros stop forcing a format.
- **Files:** `crates/rlg/src/log.rs`, `engine.rs`, `init.rs`, `tracing.rs`, `macros.rs`.
- **Interface:** `Log.format` becomes `Option<LogFormat>`; `Log::format(fmt)` unchanged for builders.
- **Test first:** `init(JSON)` then `Log::info().fire()` must produce JSON; fails today.
- **Done when:** the integration test passes for `Log::fire`, `log::info!`, `tracing::info!` and both macros.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** yes, for code reading `log.format` directly; `DEPRECATIONS.md` row (P0.7 [WP-G1]).
- **Rollback:** revert; restores the MCP default.
- **Effort:** S · **Depends on:** P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```rust
pub struct Log { pub format: Option<LogFormat>, /* ... */ }
```

#### P0.11. `caller` correct on every path [WP-C4]

- **State:** Next. F10, Verified for `log` on 2026-11-27.
- **Problem:** F10: `crates/rlg/src/logger.rs:84`, `crates/rlg/src/tracing.rs:92` and `crates/rlg-tower/src/lib.rs:300` call `fire()` from inside rlg, so `caller` is rlg's own line (`rlg/src/logger.rs:84` observed). 0.0.20 fixed part of this (PR #252, "caller fix"); the audit of 0.0.20 still saw it on these paths.
- **Change:** those paths ingest with `LogEvent::new` and set `caller` from `log::Record::file()/line()`, tracing metadata, or (tower) leave it out.
- **Files:** `crates/rlg/src/logger.rs`, `crates/rlg/src/tracing.rs`, `crates/rlg-tower/src/lib.rs`.
- **Interface:** none.
- **Test first:** `log::info!` from a test file must give that file and line.
- **Done when:** the test passes for `log`, `tracing` and tower.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** none (a field value becomes correct).
- **Rollback:** revert.
- **Effort:** S · **Depends on:** none · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P0.12. Formats follow their specs or go [WP-C5]

- **State:** Next. F11 present at `9422375`; D3 made.
- **Problem:** F11: CEF header misassigned and unescaped; "ELF" and "W3C" invented (`crates/rlg-core/src/format.rs:21-24`); Apache puts the level in the status slot; GELF `timestamp` is a string and `level` uses rlg's scale; MCP uses `notifications/log` (`record/json.rs:265`) instead of `notifications/message`; logfmt escapes neither `\` nor newlines (the last partly fixed by P0.2 [WP-S2]).
- **Change:** per D3: remove ELF and W3C; make CLF real NCSA Common Log Format; keep Apache only as true Combined Log Format for HTTP records (rlg-tower); fix CEF, GELF, ECS, logfmt and MCP against their specs. An ADR records the decision, then one renderer module per kept format under `crates/rlg-core/src/record/format/`, built on the P0.2 [WP-S2] escapers.
- **Files:** `crates/rlg-core/src/format.rs`, `crates/rlg-core/src/record/{json,text}.rs`, new `crates/rlg-core/src/record/format/*.rs`, `docs/adr/0016-format-cuts.md`.
- **Interface:** `LogFormat` loses two variants and becomes `#[non_exhaustive]`.
- **Test first:** per-format conformance snapshots, starting with a CEF record whose description contains `|` and `\n`.
- **Done when:** every kept format has a snapshot test against a spec example; `rlg-cli` parses every format that has a reader.
- **Gate:** snapshot tests in `ci / Check & Test`; the `conformance` job.
- **Breaking:** yes: `LogFormat` variants change and output bytes change; `DEPRECATIONS.md` rows for ELF and W3C (P0.7 [WP-G1]).
- **Rollback:** restore the variants as deprecated aliases in a patch release.
- **Effort:** L · **Depends on:** P0.2 [WP-S2] (done), P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```rust
#[non_exhaustive]
pub enum LogFormat { CLF, Combined, CEF, GELF, ECS, JSON, NDJSON, Logfmt, OTLP, MCP, /* ... */ }
```

#### P0.13. journald native protocol [WP-C6]

- **State:** Partial. binary framing and `SYSLOG_IDENTIFIER` shipped in 0.0.21 (`crates/rlg/src/sink/journal.rs:47`); left: structured fields and the large-record fallback.
- **Problem:** F12: no `CODE_FILE`, `CODE_LINE`, `RLG_COMPONENT` or `TRACE_ID` fields; datagrams over `SO_SNDBUF` fail silently.
- **Change:** structured fields (`RLG_COMPONENT`, `CODE_FILE`, `CODE_LINE`, `TRACE_ID`) and a memfd fallback (`memfd_create` + `SCM_RIGHTS`) for large records, counted in stats if it fails. The shipped framing is shown below.
- **Files:** `crates/rlg/src/sink/journal.rs`, `crates/rlg/src/sink.rs`.
- **Interface:** none (new journald fields only).
- **Test first:** encode `"x\nPRIORITY=0"` and assert the datagram decodes to one `MESSAGE` field (shipped); new: a 300 KiB record goes through the memfd path and decodes intact; a record from a span carries `TRACE_ID`.
- **Done when:** both new tests pass on Linux CI.
- **Gate:** `ci / Check & Test` (required); a `journald_encode` fuzz target (P1.15 [WP-V1]).
- **Breaking:** none.
- **Rollback:** revert; large records fail silently again.
- **Effort:** M · **Depends on:** P1.2 [WP-R1] (counts the fallback failure) · **Owner:** Sebastien Rousseau

```rust
fn push_field(buf: &mut Vec<u8>, key: &[u8], value: &[u8]) {
    buf.extend_from_slice(key);
    if value.contains(&b'\n') {
        buf.push(b'\n');
        buf.extend_from_slice(&(value.len() as u64).to_le_bytes());
        buf.extend_from_slice(value);
    } else {
        buf.push(b'=');
        buf.extend_from_slice(value);
    }
    buf.push(b'\n');
}
```

```text
journalctl -t myapp -o verbose   # shows CODE_FILE, CODE_LINE, RLG_COMPONENT, TRACE_ID
```

#### P0.14. Small correctness fixes [WP-C7]

- **State:** Next. F13, Read.
- **Problem:** F13: `SpanExporter::flush` uses blocking `send` and can wait past its timeout (`rlg-otlp/src/spans.rs:111`); per-record `std::env::var` in the journald and os_log sinks (`sink.rs:263`, `:312`); `LogLevel` ordering puts `NONE`/`DISABLED` below `TRACE` (now `crates/rlg-core/src/level.rs:59-62,148`); `parse_rust_log` ignores `off`.
- **Change:** `try_send` with a fallback wait bounded by the remaining timeout; read the environment once at sink construction; reorder `LogLevel` so `NONE` filters everything; parse `off`.
- **Files:** `crates/rlg-otlp/src/spans.rs`, `crates/rlg/src/sink.rs`, `crates/rlg-core/src/level.rs`, `crates/rlg/src/init.rs`.
- **Interface:** `LogLevel` ordering changes.
- **Test first:** flush with a full queue returns within its timeout; a property test that `includes` matches the engine gate for every level pair; `RUST_LOG=off` emits nothing.
- **Done when:** the three tests pass.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** `LogLevel` ordering is observable through `Ord`; `DEPRECATIONS.md` row (P0.7 [WP-G1]).
- **Rollback:** revert per fix; independent commits.
- **Effort:** S · **Depends on:** P0.7 [WP-G1] (ordering) · **Owner:** Sebastien Rousseau

```rust
assert!(LogLevel::NONE > LogLevel::FATAL); // NONE filters everything
```

#### P0.15. Maintenance release 0.0.24

- **State:** Next. prepared on `feat/v0.0.24`; waits for the maintainer's review and merge.
- **Problem:** F40, F41; two Dependabot pull requests (#275, #278) could not pass because the new versions had no cargo-vet entry.
- **Change:** libc 0.2.192, mio 1.2.6, rmcp 3.17.0, rustix 1.1.7, thiserror 2.0.24 and uuid 1.30.0, each with an audit entry; tokio stays at 1.54.2, because 1.55.0 brings a second `windows-link` that `deny.toml` refuses. Shared pipelines named by the release they are pinned to. The demo image moves to cloudcdn.pro under a name that carries the version. The repository's plan becomes this one.
- **Files:** `Cargo.lock`, `supply-chain/audits.toml`, `.github/workflows/*.yml`, `README.md`, `docs/IMPLEMENTATION-PLAN.md`, `docs/SUMMARY.md`.
- **Interface:** none.
- **Test first:** `cargo vet --locked` fails on #275 and #278 and passes on the branch.
- **Done when:** the release exists, #275 and #278 are closed with a link to it, and `curl -o /dev/null -w '%{http_code}' https://cloudcdn.pro/rlg/v1/images/demo-0.0.24.gif` prints 200.
- **Gate:** the 17 required checks; `cargo-vet`.
- **Breaking:** none.
- **Rollback:** revert the pull request; the published image stays.
- **Effort:** S · **Depends on:** the cloudcdn.pro pull request that carries the image · **Owner:** Sebastien Rousseau

```text
cargo vet --locked && cargo deny check
```

#### P1.1. `Sink` trait and fan-out [WP-A1]

- **State:** Next. F14 present at `9422375`.
- **Problem:** F14: `PlatformSink` is a closed enum holding a bare `File` (`crates/rlg/src/sink.rs:48`), so rotation, test capture, network sinks, OTLP log export and fan-out cannot plug in.
- **Change:** an ADR, then the trait below. `PlatformSink` variants become `StdoutSink`, `FileSink`, `RotatingFileSink` (from `rotation.rs`), `JournaldSink`, `OsLogSink`; `set_sink` takes `impl Sink`; rlg-test gains a `CaptureSink` that captures records fired by code under test.
- **Files:** `crates/rlg/src/sink.rs`, `crates/rlg/src/sink/*.rs`, `crates/rlg/src/engine.rs`, `crates/rlg/src/rotation.rs`, `crates/rlg-test/src/lib.rs`, `docs/adr/0017-sink-trait.md`.
- **Interface:** the `Sink` trait, `Record` and `Fanout` below.
- **Test first:** a `CaptureSink` test in rlg-test that fires three records from code under test and asserts all three are captured; fails today (no capture exists).
- **Done when:** every built-in sink implements `Sink`; the reliability suite (P1.2 [WP-R1]) runs against each.
- **Gate:** `cargo semver-checks` (made required in P1.17 [WP-Q2]); the reliability suite.
- **Breaking:** yes; `PlatformSink` kept one release as a deprecated alias that builds the matching sink (P0.7 [WP-G1]).
- **Rollback:** keep the alias path; revert the trait in a patch only before any satellite depends on it.
- **Effort:** L · **Depends on:** P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```rust
pub trait Sink: Send + 'static {
    /// Called once per drained batch, records already formatted and
    /// framed for this sink.
    fn write_batch(&mut self, records: &[Record<'_>]) -> std::io::Result<()>;
    /// Make buffered records durable (called when the queue drains
    /// and at flush and shutdown).
    fn flush(&mut self) -> std::io::Result<()> { Ok(()) }
    /// Per-sink format; `None` uses the engine default.
    fn format(&self) -> Option<LogFormat> { None }
}

pub struct Record<'a> {
    pub level: LogLevel,
    pub bytes: &'a [u8],
    pub log: &'a Log,
}

pub struct Fanout(Vec<Box<dyn Sink>>);
```

#### P1.2. Stats and an overflow policy [WP-R1]

- **State:** Next. F15, Read.
- **Problem:** F15: drops are counted only in `TuiMetrics`, failed writes are not counted, there is no public stats API, and `push_evicting` frees evicted records on the caller (`sharded_queue.rs:115-134` at `1f95916`).
- **Change:** counters in a cache-line-padded struct (`crossbeam_utils::CachePadded`) so producers and the flusher do not share a line; producers touch only `accepted` and `dropped`. `DropNewest` becomes the default: it keeps the producer O(1) and frees nothing on the producer thread.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/sharded_queue.rs`, `crates/rlg/src/lib.rs`.
- **Interface:** `OverflowPolicy`, `EngineStats`, `stats()` and `set_overflow_policy()` below.
- **Test first:** saturate with a sink that sleeps; assert `accepted == written + dropped + queue_depth` after flush, for each policy; a sink returning errors raises `write_errors`.
- **Done when:** the saturation test passes for all three policies; the `reliability` suite exists and is required.
- **Gate:** the `reliability` suite (new, required).
- **Breaking:** additive API; the default policy changes from `DropOldest` to `DropNewest` (a default change, so a `DEPRECATIONS.md` row under D12).
- **Rollback:** set the default back to `DropOldest` in a patch release.
- **Effort:** M · **Depends on:** P1.1 [WP-A1], P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```rust
#[non_exhaustive]
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum OverflowPolicy {
    /// Refuse the new record, count it. O(1) on the producer.
    DropNewest,
    /// Evict the oldest record (today's behaviour).
    DropOldest,
    /// Wait for space, at most `timeout`, then drop and count.
    Block { timeout: std::time::Duration },
}

#[non_exhaustive]
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
pub struct EngineStats {
    pub accepted: u64,
    pub written: u64,
    pub dropped: u64,
    pub write_errors: u64,
    pub queue_depth: u64,
    pub flusher_restarts: u64,
}

impl LockFreeEngine {
    pub fn stats(&self) -> EngineStats { /* Relaxed loads */ }
    pub fn set_overflow_policy(&self, policy: OverflowPolicy) { /* AtomicU8 + timeout */ }
}
```

#### P1.3. One API reset [WP-Q3]

- **State:** Next. F16 present at `9422375`. Moved forward from WP-Q2 in plan 5.
- **Problem:** F16: `LogEvent`'s fields are public (`engine.rs:44-55`); `LogFormat`, `LogLevel` and `PlatformSink` are exhaustive (no `#[non_exhaustive]` in `crates/rlg-core/src`, Verified 2026-11-29), and `PlatformSink` has a feature-dependent variant; `FastSerializer` and engine counter methods (`inc_format`, `inc_spans`) are public. Fixing these later would add another breaking release.
- **Change:** in the same release as the `Sink` trait and the format cuts: `LogEvent` fields private behind a constructor and accessors; `#[non_exhaustive]` on `LogFormat`, `LogLevel`, `OverflowPolicy`, `EngineStats` and sink error types; `FastSerializer` and the counter methods become `pub(crate)` or move to a `#[doc(hidden)]` internal module; the feature-dependent `PlatformSink` variant goes away with the sink trait.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg-core/src/{format,level}.rs`, `crates/rlg/src/lib.rs`, new `crates/rlg/tests/public-api.txt`.
- **Interface:** `LogEvent` constructor and accessors below.
- **Test first:** a `cargo public-api` snapshot committed in this release; CI fails on any later unplanned change to it.
- **Done when:** the snapshot is committed and the diff job is green.
- **Gate:** the `public-api` diff job (P1.17 [WP-Q2]), required.
- **Breaking:** yes, planned for 0.0.25; `DEPRECATIONS.md` rows (P0.7 [WP-G1]).
- **Rollback:** none practical once released; `#[non_exhaustive]` cannot be removed without another break.
- **Effort:** M · **Depends on:** P1.1 [WP-A1], P0.12 [WP-C5], P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```rust
impl LogEvent {
    pub fn new(level: LogLevel, log: Log) -> Self;
    pub fn level(&self) -> LogLevel;
    pub fn log(&self) -> &Log;
}
```

#### P1.4. Defaults that work on first run [WP-D1]

- **State:** Next. F17; D2 made.
- **Problem:** F17: the default sink is journald on Linux and os_log on macOS, which surprises first-run users.
- **Change:** per D2: the default sink is stdout on every OS; journald and os_log are chosen explicitly (`set_sink`, config, or `RLG_SINK=journald`). An ADR records it, since it reverses the native-first default. macOS: real `os_log` through `os_log_create` with a subsystem, or document that the sink is syslog and rename it. Rewrite the tutorial around the new default.
- **Files:** `crates/rlg/src/init.rs`, `crates/rlg/src/sink.rs`, `docs/tutorials/getting-started.md`, `docs/adr/0018-stdout-default.md`.
- **Interface:** a new environment variable.
- **Test first:** `rlg::init()` on Linux with no configuration writes to stdout (captured by a subprocess test); fails today.
- **Done when:** the test passes on Linux, macOS and Windows CI.
- **Gate:** `ci / Check & Test` and `Windows builds` (required).
- **Breaking:** yes: a default changes; `DEPRECATIONS.md` row and a start-up warning one release ahead (P0.7 [WP-G1]).
- **Rollback:** set `RLG_SINK=journald`; restore the default in a patch if needed.
- **Effort:** S · **Depends on:** P1.1 [WP-A1], P0.7 [WP-G1] · **Owner:** Sebastien Rousseau

```text
RLG_SINK=journald   # stdout | file | journald | oslog
```

#### P1.5. Flush, shutdown, panics, exit [WP-R2]

- **State:** Open. F18; after M2.
- **Problem:** F18: there is no flush that keeps the engine running; `ingest` after shutdown is not counted; a shutdown race exists between the flag and the queue; a flusher panic is invisible and a spawn failure poisons `ENGINE`; exit paths lose records without documentation.
- **Change:** `ENGINE.flush(timeout)`: the flusher drains, flushes sinks and acknowledges through a one-shot; the engine keeps running; `RlgLogger::flush` calls it. `ingest` after shutdown counts the record as dropped (`shutdown_flag` checked with `Relaxed`, no lock). The flusher re-checks the queue after seeing the flag. The flusher body runs under `catch_unwind`; a panic increments `flusher_restarts` and restarts the loop with a fresh sink handle; spawn failure leaves a "no flusher" state that `stats()` reports. `FlushGuard` stays; `docs/how-to/operate.md` documents exit paths (`process::exit` and `panic = "abort"` lose the queue; install the guard in `main`; optional `rlg::install_panic_flush()` flushing from the panic hook with a bounded timeout).
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/logger.rs`, `crates/rlg/src/init.rs`, `docs/how-to/operate.md`.
- **Interface:** `flush` and `install_panic_flush` below.
- **Test first:** a sink that panics on its third batch: after the panic, records keep arriving and `stats().flusher_restarts == 1`; `flush` returns `Ok` with records written and the engine still accepting.
- **Done when:** both tests pass; the shutdown race test passes under loom on the real queue (P1.15 [WP-V1]).
- **Gate:** the `reliability` suite (required).
- **Breaking:** none.
- **Rollback:** revert; `flush` is additive.
- **Effort:** M · **Depends on:** P1.2 [WP-R1] · **Owner:** Sebastien Rousseau

```rust
impl LockFreeEngine {
    pub fn flush(&self, timeout: std::time::Duration) -> Result<(), FlushTimeout>;
}
pub fn install_panic_flush(timeout: std::time::Duration);
```

#### P1.6. Config drives the pipeline [WP-A2]

- **State:** Open. F19 present at `9422375`.
- **Problem:** F19: `apply_config` sets only the level (`crates/rlg/src/engine.rs:371-373`); `from_config` and `RotatingFile` are used only by tests; hot-reload swaps an `Arc` nothing reads; `Network` destinations are skipped.
- **Change:** `ENGINE.apply(&Config)` builds a `Fanout` from `logging_destinations` (file with rotation and retention, stdout, journald, OTLP once P2.1 [WP-O1] lands), sets format, level and filters, and swaps the sink in the flusher through a reload slot (the `sink_slot` from 0.0.20 generalised to an `ArcSwap`-style handoff the flusher checks between batches). Hot-reload calls `apply` and reports errors through a callback instead of swallowing them. `Network` is rejected by validation until it exists.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/config.rs`, `crates/rlg/src/config/*.rs`, `crates/rlg/src/rotation.rs`.
- **Interface:** `apply` and `Config::watch` below.
- **Test first:** load a config naming a file and `Size(1 KiB)` rotation, log 10 KiB, assert archives exist; fails today.
- **Done when:** the test passes; a hot-reload that changes the level takes effect without restarting the flusher.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** behaviour change for configs that relied on being ignored (CHANGELOG, migration note).
- **Rollback:** `apply` falls back to level-only in a patch release.
- **Effort:** L · **Depends on:** P1.1 [WP-A1] · **Owner:** Sebastien Rousseau

```rust
impl LockFreeEngine {
    pub fn apply(&self, config: &Config) -> Result<(), ConfigError>;
}
Config::watch(path, |result: Result<(), ConfigError>| { /* reload outcome */ });
```

#### P1.7. Per-target filtering [WP-A3]

- **State:** Open. F20.
- **Problem:** F20: `RUST_LOG` is flattened to one level; `RlgLayer` filters other layers through `enabled`.
- **Change:** parse the `RUST_LOG` directive grammar (`target=level`, `off`, span-name filters later) into a sorted directive table held in an `ArcSwap`; the hot path does one atomic load plus a prefix match on `&'static str` targets, cached per callsite. `RlgLayer` uses `tracing_subscriber::layer::Filter` (per-layer filtering); level changes call `tracing_core::callsite::rebuild_interest_cache`. The `log` facade's `set_max_level` follows the table's maximum.
- **Files:** `crates/rlg/src/init.rs`, new `crates/rlg/src/filter.rs`, `crates/rlg/src/tracing.rs`, `crates/rlg/src/logger.rs`.
- **Interface:** the `RUST_LOG` directive grammar below.
- **Test first:** `warn,mycrate=debug` lets `mycrate` debug through and stops `hyper` info.
- **Done when:** the test passes; a bench shows the filter adds no lock to `ingest()`.
- **Gate:** `ci / Check & Test` (required); the bench regression gate (P1.14 [WP-B1]).
- **Breaking:** none (filtering becomes finer).
- **Rollback:** revert to the flat level.
- **Effort:** M · **Depends on:** P1.6 [WP-A2] · **Owner:** Sebastien Rousseau

```text
RUST_LOG=warn,mycrate=debug,hyper=off
```

#### P1.8. `init()` installs `RlgLayer` [WP-A4]

- **State:** Open. F21.
- **Problem:** F21: span context, scrub, span export and `traceparent` need hand-built setup.
- **Change:** with the `tracing-layer` feature, `init()` installs `registry().with(RlgLayer)`; `RlgSubscriber` is deprecated in 0.0.27 and removed in 0.0.28, or the first release at least 90 days after the deprecation if that is later.
- **Files:** `crates/rlg/src/init.rs`, `crates/rlg/src/tracing.rs`, `DEPRECATIONS.md`.
- **Interface:** `rlg::init()` installs the layer when the feature is on.
- **Test first:** with only `rlg::init()`, a `tracing::info!` inside a span carries the span's trace id; fails today.
- **Done when:** the test passes; `RlgSubscriber` carries `#[deprecated]` and a `DEPRECATIONS.md` row.
- **Gate:** `Feature combinations` (cargo-hack) and `ci / Check & Test`.
- **Breaking:** none in 0.0.27; the removal lands in M5 or later.
- **Rollback:** revert `init()`; `RlgSubscriber` still exists.
- **Effort:** S · **Depends on:** P1.7 [WP-A3] · **Owner:** Sebastien Rousseau

```rust
let _guard = rlg::init()?; // installs registry().with(RlgLayer) when tracing-layer is on
```

#### P1.9. No formatting on the producer [WP-P1]

- **State:** Open. F22.
- **Problem:** F22: `Log::build` formats an ISO timestamp and allocates (`log.rs:161`, `datetime.rs:144-164` at `1f95916`), copies the description, and `with()` runs `serde_json::to_value` per attribute.
- **Change:** `Log.time` becomes a `Timestamp(u64)` (Unix nanos from `SystemTime`, or a TSC-calibrated clock behind a feature), formatted on the flusher; `description: Cow<'static, str>`; attributes in `SmallVec<[(Key, Value); 4]>` with `Key = Cow<'static, str>`; `Value` a small enum so integers and static strings never touch `serde_json`. Deletes the P0.9 [WP-C2] time parser.
- **Files:** `crates/rlg/src/log.rs`, `crates/rlg/src/datetime.rs`, `crates/rlg-core/src/record.rs`, `crates/rlg-core/src/record/*.rs`.
- **Interface:** `Timestamp` and `Value` below.
- **Test first:** a counting allocator test (`#[global_allocator]` in a dedicated test binary): `Log::info("static").fire()` performs 0 allocations on the caller; one `with("k", 1u64)` performs 0.
- **Done when:** the allocation test passes in CI.
- **Gate:** the allocation test (required); the bench regression gate.
- **Breaking:** yes (`Log` fields); a migration note and `DEPRECATIONS.md` rows 90 days ahead.
- **Rollback:** none practical after release; a field-shape change.
- **Effort:** L · **Depends on:** P0.9 [WP-C2] · **Owner:** Sebastien Rousseau

```rust
pub struct Timestamp(pub u64); // Unix nanoseconds
pub enum Value { Str(Cow<'static, str>), I64(i64), U64(u64), F64(f64), Bool(bool), Json(serde_json::Value) }
```

#### P1.10. Buffer sizing and memory [WP-P2]

- **State:** Open. F23.
- **Problem:** F23: capacity is fixed at 65,536; `LogEvent` size is not tracked.
- **Change:** capacity configurable at engine start (`RLG_BUFFER`, `Config::buffer_capacity`); default stays 65,536. `LogEvent` size tracked by a `const` assertion (target: 64 bytes after P1.9 [WP-P1]).
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/config.rs`.
- **Interface:** `RLG_BUFFER` and `Config::buffer_capacity`; the size assertion below.
- **Test first:** `RLG_BUFFER=1024` gives `stats().queue_depth` capped at 1,024 under saturation.
- **Done when:** the test passes and the const assertion compiles.
- **Gate:** `ci / Check & Test` (required).
- **Breaking:** none.
- **Rollback:** ignore the variable.
- **Effort:** S · **Depends on:** P1.9 [WP-P1] · **Owner:** Sebastien Rousseau

```rust
const _: () = assert!(core::mem::size_of::<LogEvent>() <= 64);
```

#### P1.11. Batch writes [WP-P3]

- **State:** Open. F24.
- **Problem:** F24: two syscalls per record; a 5 ms park timeout when idle; `fast-queue` shards drained in order (`sharded_queue.rs:146-153` at `1f95916`).
- **Change:** the flusher formats a whole drained batch into `fmt_buf` and calls `Sink::write_batch` once; `FileSink` and `StdoutSink` issue one `write_all` per batch; stdout is locked once per batch. Park without the 5 ms timeout when the queue is empty (the `flusher_idle` handshake already wakes it); keep a 100 ms backstop. Drain shards round-robin.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg/src/sink/*.rs`, `crates/rlg/src/sharded_queue.rs`.
- **Interface:** none.
- **Test first:** `strace -c` in a CI test counts at most one `write` per 64 records; idle wake-ups at most 10 per second over 5 s.
- **Done when:** both measurements hold in CI.
- **Gate:** the bench regression gate (P1.14 [WP-B1]).
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** M · **Depends on:** P1.1 [WP-A1] · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P1.12. `RlgLayer` without per-event cloning [WP-P4]

- **State:** Open. F25.
- **Problem:** F25: events clone their scope's span maps (`layer.rs:149` at `1f95916`).
- **Change:** span fields stored as `Arc<[(Key, Value)]>` snapshots rebuilt on `on_record`; events hold `Arc`s to their scope's snapshots; ids cloned for the innermost span only; `component` and `span` as `&'static str`; `caller` deferred as `(&'static str, u32)`; scrub moves to the flusher (P2.2 [WP-O2]).
- **Files:** `crates/rlg/src/tracing/layer.rs`, `crates/rlg/src/tracing.rs`.
- **Interface:** none.
- **Test first:** a bench with three nested spans and five fields each, compared with `tracing_subscriber::fmt` into `io::sink`; the allocation count per event drops to at most one.
- **Done when:** the bench is in the suite and the allocation count holds.
- **Gate:** the bench regression gate.
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** M · **Depends on:** P1.9 [WP-P1] · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P1.13. Exporter efficiency [WP-P5]

- **State:** Open. F26.
- **Problem:** F26: `Connection: close` per batch, re-resolved endpoints, inline retries that block new spans, `serde_json::Value` trees.
- **Change:** keep-alive connections reused across batches (read the response body to completion), cached `Endpoint` and resolved address, retries scheduled by the worker without blocking new spans (a retry queue with deadlines), and a streaming encoder writing JSON directly.
- **Files:** `crates/rlg-otlp/src/http.rs`, `crates/rlg-otlp/src/blocking_http.rs`, `crates/rlg-otlp/src/spans.rs`, `crates/rlg-otlp/src/traces.rs`.
- **Interface:** none.
- **Test first:** against a local collector, one TCP connection serves 100 batches (counted by the test server).
- **Done when:** the test passes; the exporter bench shows spans per second up over the 0.0.28 baseline.
- **Gate:** an exporter bench (spans per second to a local collector) in the suite.
- **Breaking:** none.
- **Rollback:** revert.
- **Effort:** M · **Depends on:** P0.9 [WP-C2] · **Owner:** Sebastien Rousseau

```text
no public API change
```

#### P1.14. A reproducible benchmark suite [WP-B1]

- **State:** Open. F27.
- **Problem:** F27: no reproducible comparison against named competitors; `bench-publish.yml` has no threshold.
- **Change:** new `crates/rlg/benches/suite/` with criterion and an `hdrhistogram` latency harness: per-call latency p50, p99, p999 with 1, 4 and 8 producers; end-to-end time to drain 1,000,000 records into a file; sustained rate until drops begin, and drop rate at 2x that rate; `RlgLayer` with nested spans; OTLP export throughput; RSS after start and after a burst. Competitors on the same machine: `tracing` with `tracing-appender::non_blocking`, `fastrace`, `logforth`, `spdlog-rs`. Method, hardware and versions committed in `docs/BENCHMARKS.md`, generated from the run.
- **Files:** `crates/rlg/benches/suite/*.rs`, `.github/workflows/bench-publish.yml`, `docs/BENCHMARKS.md`, `benches/baseline.json`.
- **Interface:** the bench command below.
- **Test first:** `bench-publish.yml` fails on an artificial 10% regression injected in a test branch.
- **Done when:** `docs/BENCHMARKS.md` is regenerated by the workflow and the gate fails on a regression over 5%.
- **Gate:** `bench-publish.yml` on a fixed runner class.
- **Breaking:** none.
- **Rollback:** disable the threshold; the suite stays.
- **Effort:** L · **Depends on:** P1.9 [WP-P1], P1.11 [WP-P3] · **Owner:** Sebastien Rousseau

```text
cargo bench --bench suite -- --save-baseline v0.0.30
```

#### P1.15. Verification that tests the real code [WP-V1]

- **State:** Open. F3, F28.
- **Problem:** F28: loom and Kani run models (`tests/loom_engine.rs` uses a `Mutex<Vec>` model); Loom, Kani, Miri and Fuzz Smoke are not required checks; 3 `tests/test_coverage_*.rs` files assert little. F3: no fuzz target for `Root::resolve`, the journald encoder or the OTLP endpoint parser.
- **Change:** loom: run `ShardedQueue`, `push` and the `flusher_idle` park/wake handshake under `--cfg loom` (a loom-compatible atomics shim). Kani: prove `accepted == written + dropped + depth` for the counter logic, the OTLP severity mapping and timestamp conversion. Fuzz: `journald_encode` (P0.13 [WP-C6]), `otlp_endpoint` (P0.3 [WP-S3]), `mcp_root` (P0.1 [WP-S1]) alongside the existing five; all in `fuzz-smoke.yml` and proposed to OSS-Fuzz (`docs/OSS-FUZZ.md`). Property tests: render then parse is the identity for JSON, NDJSON, logfmt, OTLP and MCP. Replace `tests/test_coverage_*.rs` with behaviour tests; add `scripts/check-assertions.py`. Add Loom, Kani, Miri and Fuzz Smoke to the ruleset's required checks.
- **Files:** `crates/rlg/src/sharded_queue.rs`, `crates/rlg/tests/loom_engine.rs`, `crates/rlg/src/kani_proofs.rs`, `fuzz/fuzz_targets/*.rs`, `fuzz/Cargo.toml`, `scripts/check-assertions.py`, `.github/workflows/{loom,kani,miri,fuzz-smoke}.yml`.
- **Interface:** none.
- **Test first:** the loom test on the real queue finds the P1.5 [WP-R2] shutdown race before P1.5 [WP-R2]'s fix (run against 0.0.25's queue).
- **Done when:** the four jobs are required in the `main` ruleset; `check-assertions.py` passes; 8 fuzz targets run per PR.
- **Gate:** Loom, Kani, Miri, Fuzz Smoke (required).
- **Breaking:** none.
- **Rollback:** remove a job from the required list; the jobs keep running.
- **Effort:** L · **Depends on:** P1.2 [WP-R1], P1.5 [WP-R2], P0.13 [WP-C6] · **Owner:** Sebastien Rousseau

```text
RUSTFLAGS="--cfg loom" cargo test --test loom_engine --release
```

#### P1.16. cargo-vet burn-down [WP-Q1]

- **State:** Open. F36: 170 exemptions on 2026-12-30.
- **Problem:** F36: 170 exemptions and no gate that stops the count growing.
- **Change:** import audit sets from Mozilla, Google, Bytecode Alliance and `cargo-vet`'s registry; audit the network and parsing crates (rmcp, axum, hyper, tokio, serde_json, regex) or trust their publishers explicitly; commit the exemption count in `scripts/vet-exemptions.txt` and fail CI if it grows. Make `cargo-vet` a required check. Target: under 40 exemptions by 0.0.35.
- **Files:** `supply-chain/config.toml`, `supply-chain/audits.toml`, `supply-chain/imports.lock`, `scripts/vet-exemptions.txt`, `.github/workflows/cargo-vet.yml`.
- **Interface:** none.
- **Test first:** the count check fails when an exemption is added in a test branch.
- **Done when:** the count is under 40 and the check is required.
- **Gate:** `cargo-vet` (required).
- **Breaking:** none.
- **Rollback:** raise the committed count with a reason.
- **Effort:** L · **Depends on:** none (start early; it is independent of M2) · **Owner:** Sebastien Rousseau

```text
grep -c '^\[\[exemptions' supply-chain/config.toml   # under 40
```

#### P1.17. Architecture debt [WP-Q2]

- **State:** Open. F37.
- **Problem:** F37: `rlg` dev-depends on `rlg-cli` (a cycle); no `public-api` snapshot; `cargo semver-checks` runs but is not a required check, though the C2 gate assumed it was.
- **Change:** move the round-trip tests into `rlg-cli`'s own tests; `cargo hack check --each-feature --no-dev-deps` in CI; a `public-api` snapshot (`cargo public-api`) committed and diffed in CI; add semver-checks and the `public-api` diff to the ruleset's required checks. The API items that used to be here moved to P1.3 [WP-Q3] (0.0.25), so callers adapt once.
- **Files:** `crates/rlg/Cargo.toml`, `crates/rlg-cli/tests/`, `.github/workflows/{semver-checks,features,ci}.yml`.
- **Interface:** none.
- **Test first:** `cargo tree -p rlg -e dev | grep rlg-cli` finds the cycle today.
- **Done when:** the grep is empty and both checks are required.
- **Gate:** semver-checks and `public-api` (required).
- **Breaking:** none.
- **Rollback:** remove from the required list.
- **Effort:** S · **Depends on:** P1.3 [WP-Q3] · **Owner:** Sebastien Rousseau

```text
cargo public-api -p rlg --diff-git-checkouts v0.0.34 HEAD
```

#### P2.1. OTLP logs and metrics from the engine [WP-O1]

- **State:** Open. F29.
- **Problem:** F29: no engine metrics, OTLP log export is manual, no `eventName`.
- **Change:** `rlg_otlp::OtlpSink` implements `Sink`: batches formatted records as OTLP log records (P0.9 [WP-C2]), with resource attributes, retries and stats; logs from `Log::fire` and the `log` facade carry the current trace context when `RlgLayer` is installed (a thread-local "current span ids" the layer maintains on enter and exit). `Log::event(name)` sets OTLP `eventName`. `rlg_otlp::MetricsExporter` exports `EngineStats` and `SpanExportStats` as OTLP sums and gauges every 30 s. One configuration: `rlg_otlp::install_from_env()` reads the standard `OTEL_*` variables and wires logs, traces and metrics.
- **Files:** `crates/rlg-otlp/src/{lib,logs,metrics}.rs`, `crates/rlg/src/log.rs`, `crates/rlg/src/tracing/layer.rs`.
- **Interface:** `install_from_env()` and `Log::event` below.
- **Test first:** the conformance job's collector receives a log record with the active span's trace id and an `eventName`; fails today.
- **Done when:** the conformance job checks all three signals.
- **Gate:** the `conformance` job (required).
- **Breaking:** none.
- **Rollback:** do not install the sink; additive.
- **Effort:** L · **Depends on:** P0.9 [WP-C2], P1.1 [WP-A1], P1.2 [WP-R1] · **Owner:** Sebastien Rousseau

```rust
let _otel = rlg_otlp::install_from_env()?; // logs, traces, metrics from OTEL_* variables
Log::info("checkout").event("order.placed").fire();
```

#### P2.2. Redaction enforced engine-wide [WP-O2]

- **State:** Open. F30.
- **Problem:** F30: redaction is per tracing layer and misses common secret and PII classes.
- **Change:** `ENGINE.set_scrub(impl Scrub)` runs in the flusher for every record on every path; `RlgLayer::with_scrub` keeps working for span attributes. rlg-redact packs: `Redactor::secrets()` (OpenAI and Anthropic `sk-`, GitHub `ghp_`/`gho_`/`ghs_`/`github_pat_`, Slack `xox`, Stripe `sk_live_`, Google `AIza`, PEM private keys, Basic auth, URL credentials, AWS secret keys), `Redactor::pii()` (email, phone, IPv4, IPv6, card numbers with a Luhn check); key-based rules (`password`, `passwd`, `secret`, `token`, `api_key`, `authorization`, `cookie`, `set-cookie`) that replace the whole value; a `Cow` fast path that allocates only on a match.
- **Files:** `crates/rlg/src/engine.rs`, `crates/rlg-redact/src/*.rs`.
- **Interface:** `ENGINE.set_scrub` below.
- **Test first:** every pattern with a positive and a negative case; a `Log::fire` record with `password=hunter2` is scrubbed with the engine hook set.
- **Done when:** the tests pass; the `redact_scrub` fuzz target covers the new packs.
- **Gate:** `ci / Check & Test` (required); Fuzz Smoke.
- **Breaking:** none (opt-in).
- **Rollback:** unset the hook.
- **Effort:** M · **Depends on:** P1.12 [WP-P4] · **Owner:** Sebastien Rousseau

```rust
rlg::ENGINE.set_scrub(rlg_redact::Redactor::secrets().and(rlg_redact::Redactor::pii()));
```

#### P2.3. TLS behind a feature [WP-X1]

- **State:** Open. F31.
- **Problem:** F31: rlg-otlp speaks plain HTTP only, so credentials to a remote collector travel in plaintext; the refusal planned in P0.3 [WP-S3] was dropped for this fix.
- **Change:** a `tls` feature in rlg-otlp using `rustls` with `webpki-roots` or platform verification; `https://` accepted when the feature is on. ADR superseding 0015 (local-collector transport stays the documented default).
- **Files:** `crates/rlg-otlp/Cargo.toml`, `crates/rlg-otlp/src/http.rs`, `docs/adr/0019-otlp-tls.md`, `scripts/dependency-baseline.json`.
- **Interface:** the `tls` feature below.
- **Test first:** an `https://` endpoint with a test CA is refused without the feature and accepted with it.
- **Done when:** the test passes; `cargo hack check --each-feature` covers `tls`.
- **Gate:** `Feature combinations` (cargo-hack); `cargo-deny`; the dependency baseline (rustls adds crates, recorded deliberately).
- **Breaking:** none.
- **Rollback:** remove the feature.
- **Effort:** M · **Depends on:** none · **Owner:** Sebastien Rousseau

```sh
cargo add rlg-otlp --features tls
```

#### P2.4. rlg-mcp for agents [WP-X2]

- **State:** Open. F2, F32; the token half may move to 0.0.25 under D8.
- **Problem:** F2: non-loopback binds need no token. F32: no MCP semantic conventions, a 16 MiB stdin line cap, and `rlg-cli::parse_record` reads only the JSON record shape.
- **Change:** bearer-token auth for HTTP transports (the token from a file, constant-time comparison); loopback stays the default bind. OAuth 2.1 is out of scope (D1, P2.9). Stdin line cap lowered to 1 MiB. Emit the OpenTelemetry MCP semantic conventions (development status; pinned through `OTEL_SEMCONV_STABILITY_OPT_IN`). Read every rlg output format (MCP envelopes, logfmt, OTLP, ECS) in `rlg-cli::parse_record`.
- **Files:** `crates/rlg-mcp/src/transport/guard.rs`, `crates/rlg-mcp/src/main.rs`, `crates/rlg-cli/src/lib.rs`.
- **Interface:** the `--token` flag below.
- **Test first:** a request to a non-loopback bind without `Authorization: Bearer` gets 401; with the token from the file, 200; `parse_record` round-trips every kept format.
- **Done when:** the tests pass.
- **Gate:** `MCP manifests name the shipped version` (required); `ci / Check & Test`.
- **Breaking:** yes for remote binds without a token; `DEPRECATIONS.md` row 90 days ahead (D7, D8).
- **Rollback:** accept tokenless remote binds with a warning again.
- **Effort:** M · **Depends on:** P0.1 [WP-S1], P0.12 [WP-C5], D8 · **Owner:** Sebastien Rousseau

```text
rlg-mcp --root /var/log/app --bind 0.0.0.0:8080 --allow-remote --token /run/secrets/rlg-mcp-token
```

#### P2.5. Finish or label every satellite [WP-X4]

- **State:** Open. F33.
- **Problem:** F33: `uring` has no batched submission; rlg-ebpf, rlg-wasm and rlg-test are incomplete and not labelled.
- **Change:** `uring`: implement batched submission or remove the variant. rlg-ebpf: real eBPF enrichment or mark experimental. rlg-wasm: build the WASI 0.2 component, update `rlg.wit`, or mark experimental. rlg-test: `CaptureSink` (P1.1 [WP-A1]) delivers the missing capture. Each decision in an ADR; experimental crates say so in their Cargo `description`, README and crate docs.
- **Files:** `crates/rlg/src/sink/uring.rs`, `crates/rlg-ebpf/`, `crates/rlg-wasm/`, `crates/rlg-test/`, each crate's `Cargo.toml` and `README.md`, `docs/adr/`.
- **Interface:** Cargo descriptions change for experimental crates.
- **Test first:** a docs check that fails when a crate listed as experimental in `docs/` lacks "Experimental" in its Cargo description.
- **Done when:** every satellite is complete or labelled; the check passes.
- **Gate:** the docs check in `Docs lint, manual and links` (required).
- **Breaking:** removing `uring` is breaking; `DEPRECATIONS.md` row first.
- **Rollback:** relabel.
- **Effort:** M · **Depends on:** P1.1 [WP-A1] · **Owner:** Sebastien Rousseau

```toml
description = "Experimental: eBPF enrichment for rlg records (not production-ready)"
```

#### P2.6. Documentation to match [WP-D2]

- **State:** Open. F34; narrowed on 2026-12-30, because 0.0.22 and later releases fixed the README feature table, the crate README and the anchor.
- **Problem:** F34: no runbook, one `ignore` doc block (`crates/rlg-tower/src/lib.rs:14`), `InitError` and sink errors lack help text, `docs/COMPARISON.md` predates span context, and terminal escaping in `rlg-cli` and `rlg-report` is only partial (`docs/THREAT-MODEL.md`, boundary 8).
- **Change:** update `docs/COMPARISON.md`; escape control characters in every line the two readers print; every `ignore` doc block compiles or becomes `no_run` with a reason; `InitError` and sink errors get help text like `RlgError`; `docs/how-to/operate.md` (runbook: sizing the buffer, reading the metrics, journald limits, upgrades) and `docs/THREAT-MODEL.md` kept current; extend `scripts/check-doc-versions.sh` to feature tables and `SECURITY.md`.
- **Files:** `docs/COMPARISON.md`, `crates/rlg-cli/src/`, `crates/rlg-report/src/`, `crates/rlg/src/error.rs`, `crates/rlg/src/init.rs`, `docs/how-to/operate.md`, `scripts/check-doc-versions.sh`.
- **Interface:** none.
- **Test first:** `check-doc-versions.sh` fails on a feature-table default that differs from `Cargo.toml`.
- **Done when:** the `ignore` count is 0 and the extended check passes.
- **Gate:** `Docs lint, manual and links`, `Docs build (nightly, docsrs)` (required).
- **Breaking:** none.
- **Rollback:** revert docs.
- **Effort:** M · **Depends on:** M2 to M8 (docs describe what shipped) · **Owner:** Sebastien Rousseau

```text
grep -rc '```ignore' crates/*/src | awk -F: '{s+=$2} END {print s}'   # must reach 0
```

#### P2.7. Packaging [WP-K1]

- **State:** Open. F35.
- **Problem:** F35: PKGBUILD has no real `sha256sums` and misses binaries; v0.0.23 archives are attested (`release.yml:383`) but the release carries neither the provenance file nor a Sigstore bundle per archive (Scorecard Signed-Releases 8, 2026-12-29); no linux-gnu archives; the file sink does not reopen after external rotation.
- **Change:** PKGBUILD with real `sha256sums` and every binary (`rlg`, `rlg-report`, `rlg-mcp`); Debian packaging from `debian/` updated or removed; Nix flake outputs checked in CI. Release assets: SLSA provenance (`*.intoto.jsonl`) attached to the GitHub release, CycloneDX SBOMs, cosign signatures for images, Sigstore bundle per archive, x86_64 and aarch64 linux-gnu archives. File sink reopens on `SIGHUP` or when the inode changes.
- **Files:** `PKGBUILD`, `debian/`, `flake.nix`, `.github/workflows/release.yml`, `crates/rlg/src/sink/file.rs`.
- **Interface:** `SIGHUP` reopens the file sink.
- **Test first:** move the log file away, send `SIGHUP`, log again: a new file appears at the path; fails today.
- **Done when:** Scorecard Signed-Releases reads 10; `makepkg --verifysource` passes; the reopen test passes.
- **Gate:** `release.yml` signature and SBOM check; `Reproducible crate packages` (required).
- **Breaking:** none.
- **Rollback:** revert per item.
- **Effort:** M · **Depends on:** P1.1 [WP-A1] · **Owner:** Sebastien Rousseau

```text
kill -HUP <pid>   # the file sink reopens its path
```

### Release Map

| Release | Phase | Items | Breaking | Categories Lifted | Target |
| --- | --- | --- | --- | --- | --- |
| 0.0.21 | P0 (M1) | P0.1 to P0.6 [WP-S1 to WP-S6] | No | Security and Supply Chain [C5, C6] | Shipped 2026-11-28 (PR #253) |
| 0.0.22 | None | Docs, standards 0.0.16 compliance, rustlogs.com joins lockstep | No | Product, DX and Observability [C8]; Documentation [R2] | Shipped 2026-11-28 (PR #255) |
| 0.0.23 | None | `rlg-core` (`no_std` + `alloc` levels, formats, formatters, re-exported by rlg); codespell, REUSE, cargo-hack in CI | No | Product, DX and Observability [C8]; Quality Gates in CI [R6]; Supply Chain and Security [R7] | Shipped 2026-11-28 (PR #258) |
| 0.0.24 | P0 | P0.15 | No | Supply Chain and Security [R7]; Documentation [R2] | Prepared, waiting for review |
| 0.0.25 | P0, P1 (M2) | P0.7 [WP-G1], P0.8 to P0.14 [WP-C1 to WP-C7: P0.8, P0.9, P0.10, P0.11, P0.12, P0.13, P0.14], P1.1 [WP-A1], P1.2 [WP-R1], P1.3 [WP-Q3], P1.4 [WP-D1], residuals of P0.4 [WP-S4] and P0.5 [WP-S5] (and the P2.4 [WP-X2] token under D8) | Yes (what breaks here depends on D7) | Architecture and Features [C1, C2]; Verification and Reliability [C3]; Product, DX and Observability [C8] | After D7; API breaks at least 90 days after the release that announces them |
| 0.0.26 | P1 (M3) | P1.5 [WP-R2], P1.6 [WP-A2] | No (configs now apply) | Verification and Reliability [C3]; Architecture and Features [C2]; Product, DX and Observability [C10] | After 0.0.25 |
| 0.0.27 | P1 (M4) | P1.7 [WP-A3], P1.8 [WP-A4] | No (`RlgSubscriber` deprecated) | Architecture and Features [C2]; Product, DX and Observability [C8] | After 0.0.26 |
| 0.0.28 | P1 (M5) | P1.9 [WP-P1], P1.10 [WP-P2] | Yes (planned, last) | Performance and Resources [C4] | At least 90 days after 0.0.27 |
| 0.0.29 | P1 (M6) | P1.11 [WP-P3], P1.12 [WP-P4], P1.13 [WP-P5] | No | Performance and Resources [C4] | After 0.0.28 |
| 0.0.30 | P1 (M7) | P1.14 [WP-B1], P1.15 [WP-V1] | No | Performance and Resources [C4]; Verification and Reliability [C9] | After 0.0.29 |
| 0.0.31 | P2 (M8) | P2.1 [WP-O1] | No | Product, DX and Observability [C7] | After 0.0.30 |
| 0.0.32 | P2 (M8) | P2.2 [WP-O2] | No | Security and Supply Chain [C5]; Product, DX and Observability [C7] | After 0.0.31 |
| 0.0.33 | P2 (M9) | P2.3 [WP-X1], P2.4 [WP-X2] | No | Security and Supply Chain [C5]; Product, DX and Observability [C7] | After 0.0.32 |
| 0.0.34 | P2, P1 (M9) | P2.5 [WP-X4], P2.6 [WP-D2], P2.7 [WP-K1], P1.17 [WP-Q2] | No | Product, DX and Observability [C8, C10]; Architecture and Features [C2]; Releases and Pre-built Binaries [R4]; Packaging and Distribution [R5] | After 0.0.33 |
| 0.0.35 | P1 (M9) | P1.16 [WP-Q1], P0.1 [WP-S1] if `--root` has not become required earlier | Yes (`--root`, announced in 0.0.21) | Security and Supply Chain [C6]; Supply Chain and Security [R7] | After 0.0.34 |

Two breaking releases, announced in advance: 0.0.25 (output, sink trait, overflow policy, API reset, formats, stdout default) and 0.0.28 (`Log` shape, `RlgSubscriber` removed). `--root` becomes required in the first release on or after 2027-02-26. A breaking change found later waits for the next planned break unless it fixes a vulnerability. Every release also clears the hygiene gate (Dependabot, alerts, audit) before its own work, ships a CHANGELOG section and release highlights, and keeps the satellites and rustlogs.com in lockstep.

Dependencies between items: P0.2 [WP-S2] (done) before P0.12 [WP-C5] and P0.13 [WP-C6]; P0.7 [WP-G1] before every M2 break; P0.9 [WP-C2] before P2.1 [WP-O1] and P1.13 [WP-P5]; P1.1 [WP-A1] before P1.2 [WP-R1], P1.6 [WP-A2], P2.1 [WP-O1], P2.7 [WP-K1] (rotation reopen) and P2.5 [WP-X4] (rlg-test); P1.9 [WP-P1] before P1.12 [WP-P4] and the final P1.14 [WP-B1] numbers. P0.11 [WP-C4] and P1.16 [WP-Q1] have no dependency and can start now. If D7 is A or B, M3 (0.0.26) may ship before the API breaks; release numbers after 0.0.25 then swap, and this map is rewritten.

**This week:** review and merge 0.0.24; decide D7, D8 and D9; write P0.11 [WP-C4]'s and P0.8 [WP-C1]'s fail-first tests on `feat/v0.0.25`.

## 8. Risks and Trade-offs

| Risk or Trade-off | Likelihood | Impact | Mitigation | Trigger to Act |
| --- | --- | --- | --- | --- |
| M2 ships breaks without deprecation entries, contradicting `docs/POLICIES.md` | High (nothing listed today) | High (the stability promise loses credibility) | D7 and P0.7 [WP-G1] before any breaking commit | A `Breaking` CHANGELOG line with no `DEPRECATIONS.md` row |
| 0.0.25 is too large to review as one release PR | Medium | Medium | Reviewed commits per item on `feat/v0.0.25`; non-breaking fixes (P0.11 [WP-C4], P0.13 [WP-C6]) may ship earlier in a patch | The branch passes 40 commits without a green CI run |
| One maintainer: Scorecard and Best Practices stay capped | Certain | Medium | Section 5 records the ceilings; D4 revisits after 0.0.30 | An adopter's procurement asks for Code-Review above 0 |
| cargo-vet exemptions grow with new features (TLS in P2.3 [WP-X1]) | Medium | Medium | P1.16 [WP-Q1]'s shrink-only count; start it now | The count rises above 170 |
| The benchmark comparison shows rlg slower than a competitor | Medium | Medium | Publish it anyway with method; fix or drop the claim | P1.14 [WP-B1]'s first run |
| Dependabot keeps opening updates that cannot pass without a written audit | High (six in December 2026) | Low | Fold them into each release with an audit entry; P1.16 [WP-Q1] imports trusted audit sets | An advisory on a held crate, tokio 1.54.2 first |

## 9. Not to Build

- **Cut** P2.8 Audit mode [WP-X3] (`OverflowPolicy::Block` with a write-ahead, hash-chained `AuditFileSink`): dropped by D1 (2026-11-27). The EU AI Act Article 12 logging duty applies from 2027-12-02 for Annex III systems; revisit when a user asks for it. `OverflowPolicy::Block` itself still ships in P1.2 [WP-R1]. No hosted MCP server is planned.
- **Cut** P2.9 OAuth 2.1 for rlg-mcp: dropped from WP-X2 by D1.
- **Cut** The plaintext-credential refusal in P0.3 [WP-S3] (requiring `.allow_insecure_remote()`): a Compose service or DaemonSet address cannot be told from a remote one before DNS; P2.3 [WP-X1] is the fix.
- **Cut** rlg-mcp tool I/O in `spawn_blocking` with a 10 s timeout (P0.1 [WP-S1]): refusing non-regular files and capping every read removes the ways a tool could block.

Unchanged and still out of scope: a second maintainer or governance change (D4, revisited after 0.0.30); new satellites (P2.5 [WP-X4] finishes or labels the existing ones first); rustlogs.com performance, accessibility, SEO and conversion work (the site follows the library in lockstep, version and docs; its own scoring is not part of this plan until it is measured); the superseded `docs/IMPLEMENTATION-PLAN-v0.1.0.md` phases (kept in the repository only because ADRs 0003 to 0014 cite its phase numbers).

## 10. Definition of Done

The plan is complete when:

- every Engineering Scorecard and Repository Standard category meets its 10/10 bar on the default branch;
- every bar's gate is a required status check;
- the last two releases kept every category (no waivers);
- every claim in the README and docs points to the test or benchmark that proves it;
- the ceilings in section 5 are lifted or still recorded with their reason.

## 11. Method and Evidence

- **Read:** plan 6 (the page) and plan 3 (the repository), `DEPRECATIONS.md`, `docs/POLICIES.md`, `docs/THREAT-MODEL.md`, `docs/BENCHMARKS.md`, `.github/workflows/`, the `main` ruleset, `glama.json`, `PKGBUILD`, and the source files each finding names, at `9422375` on 2026-12-30.
- **Not done:** the fail-first tests of the open items were not written; benchmarks were not run; the loss, panic and shutdown behaviour (F15, F18) was read, not reproduced; Linux and Windows results come from CI; rustlogs.com performance, accessibility and SEO were not measured, so no site category is scored.

| Command | Result | Date |
| --- | --- | --- |
| `git diff --stat a261ef6 9422375 -- crates` | 12 manifests and one README; no `.rs` file | 2026-12-30 |
| `cargo test --workspace --all-features --locked` | 888 passed, 0 failed (0.0.24 branch, macOS) | 2026-12-30 |
| `cargo vet --locked`; `cargo deny check` | Succeeded; advisories, bans, licences and sources ok (0.0.24 branch) | 2026-12-30 |
| `gh run list -b main` | Every workflow green at `9422375` | 2026-12-30 |
| `gh api repos/sebastienrousseau/rlg/rulesets/<id>` | Active, no bypass actors, 17 required checks; Loom, Kani, Miri, Fuzz Smoke, cargo-vet and semver-checks not among them | 2026-12-30 |
| Scorecard API | 8.4: Code-Review 0, Contributors 0, Branch-Protection 4, CII-Best-Practices 5, Signed-Releases 8, the rest 10 | 2026-12-29 |
| Each finding's file and line | 39 findings re-read; F15, F17, F32, F34 and F35 corrected | 2026-12-30 |
| `gh run list -R sebastienrousseau/rlg -b main` | 11 workflows green at `a261ef6` | 2026-11-29 |
| `gh api repos/sebastienrousseau/rlg/rulesets/<id>` | Ruleset active, bypass actors `[]`, 17 required checks; Loom, Kani, Miri, Fuzz Smoke and semver-checks not among them | 2026-11-29 |
| `curl api.securityscorecards.dev/.../rlg` | 8.4; Code-Review 0, Contributors 0, Branch-Protection 4, CII-Best-Practices 5, Signed-Releases 8, the rest 10 | 2026-11-29 |
| `gh release view v0.0.23 --json assets` | 5 archives (aarch64 and x86_64 macOS, aarch64 and x86_64 linux-musl, x86_64 Windows), SHA256SUMS, CycloneDX and SPDX SBOMs with Sigstore bundles; no SLSA `*.intoto.jsonl`, no per-archive bundle | 2026-11-29 |
| crates.io sparse index for the 11 crates | All at 0.0.23 | 2026-11-29 |
| `grep` of the files listed above for the audit's defects | F7, F8, F9, F11, F14, F16, F19 still present at `a261ef6` | 2026-11-29 |

## 12. Family Members

| Repository | Role | Latest Release | Plan Coverage |
| --- | --- | --- | --- |
| `sebastienrousseau/rlg` | Lead: 11 crates released in lockstep (rlg, rlg-core, rlg-cli, rlg-ebpf, rlg-mcp, rlg-otlp, rlg-redact, rlg-report, rlg-test, rlg-tower, rlg-wasm) | 0.0.23 (2026-11-28), all 11 crates on crates.io | This plan |
| `sebastienrousseau/rustlogs.github.io` | Website (rustlogs.com), joined the lockstep family in 0.0.22 | 0.0.23 live (HTTP 200, Scorecard 7.5, 2026-12-30) | This plan (version and docs in lockstep; site scoring out of scope until measured, section 9) |

## 13. Sources

Repository facts read on 2026-12-30 at `9422375`; plan 6's sources are listed with the date they were read.

- **Verified** crates.io API, download counts for rlg, its crates and the competitors in section 4, [crates.io](https://crates.io) (2026-12-30)
- **Verified** OpenSSF Scorecard, [api.securityscorecards.dev/projects/github.com/sebastienrousseau/rlg](https://api.securityscorecards.dev/projects/github.com/sebastienrousseau/rlg) (run of 2026-12-29)
- **Verified** GitHub API: pull requests, runs, ruleset, alerts, advisories and release assets of `sebastienrousseau/rlg` (2026-12-30)
- **Read** plan 6, [claude.ai/artifact/3aRpVsUaqQUZXUL1odYgXJ](https://claude.ai/artifact/3aRpVsUaqQUZXUL1odYgXJ) (2026-12-30)
- **Read** `DEPRECATIONS.md` and `docs/POLICIES.md` at `9422375` (2026-12-30)
- **Read** releases v0.0.21 to v0.0.23, [github.com/sebastienrousseau/rlg/releases](https://github.com/sebastienrousseau/rlg/releases) (2026-11-29)
- **Read** standards: `IMPLEMENTATION-PLAN-TEMPLATE.md`, `REPO-STANDARD.md`, `AGENTS.md` section 13 (2026-12-30)
- **Claimed** the specifications in section 4's Research Baseline: named from the audit, not re-read for this update
- **Claimed** the EU AI Act Article 12 date (2027-12-02 for Annex III systems): carried over from plan 5, not re-read

## 14. Plan History

| Plan Version | Date | Change |
| --- | --- | --- |
| 7 | 2026-12-30 | Updated at `9422375` and brought into the repository. Every finding re-read, five corrected, F40 and F41 added; re-scored (6.0 and 7.8); P0.15 added; M2 to M9 moved one release later; D10 closed, D7 to D9 still open |
| 6 | 2026-12-09 | Reformatted to the rlg - Plan standard; content and scores carried over, not re-verified. Work packages renumbered P0.1 to P2.9 (old WP IDs in brackets); C1 to C10 mapped onto the five engineering categories, R1 to R8 onto C1 to C8 |
| 5 | 2026-11-29 | Rewritten to the implementation-plan template: status first, findings table (F1 to F39), R1 to R8 scored, decisions D7 to D10 opened, WP-G1 added, every package given every field; repository copy to follow in the next release |
| 4 | 2026-11-29 | Status section added to the rendered artifact (M1 shipped, 0.0.22 and 0.0.23 added) |
| 3 | 2026-11-28 | Milestones renumbered (M2 to 0.0.24, M9 to end at 0.0.34); "What 0.0.21 shipped" recorded; decision 6 |
| 2 | 2026-11-27 | Plan accepted from the audit of 0.0.20 at `1f95916`: ten categories, 37 work packages, decisions 1 to 5 |
| 1 | 2026-07-04 | `IMPLEMENTATION-PLAN-v0.1.0.md`, 21 phases in 5 waves (commit `38d5acf`) |
