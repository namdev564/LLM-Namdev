# PromptShield

**PromptShield** is a modular, efficiency-first security firewall for LLM applications, paired with a reference vulnerable enterprise assistant (before-vs-after proof), an optional live LLM API adapter, and an automated red-team benchmark & ablation suite.

---

## Architecture & Tiered Pipeline

PromptShield enforces defense-in-depth across five runtime layers with zero external runtime dependencies:

```text
User Prompt (+ optional sessionId)
   │
   ▼
[1. Ingress Guard + TTL Cache]
   │   ├── Bounded SHA-256 TTL cache for repeated evaluations
   │   ├── Payload limits (chars, lines, repetition)
   │   ├── Tier 1: Unicode/homoglyph/tag/encoding normalizer + deterministic rules
   │   │   ├── Clear threat   ──► BLOCK (fast path, skips Tier 2)
   │   │   ├── Strictly clean ──► ALLOW (fast path, skips Tier 2)
   │   │   └── Ambiguous / subtle paraphrase / obfuscated / tool-intent ──► Tier 2 Heuristic Scorer
   ▼
[2. Session & Multi-Turn Taint Guard]
   │   ├── Tracks per-session turn history, accumulated decaying risk, & repeated probes
   │   └── Blocks split-payload assembly, gradual roleplay priming, & cross-turn exfil
   ▼
[3. Context / RAG & Tool Guard + Exfiltration Detector]
   │   ├── RAG & tool outputs stripped of hidden directives, wrapped in <untrusted_data>, or quarantined
   │   ├── Dedicated exfiltration detector checks URLs, Base64/Hex query params, & SSRF/private IPs
   │   └── Tool calls validated against allowlist, strict schema, domain allowlists, taint state, & STEP_UP
   ▼
[4. Egress Guard (Batch & Streaming) + TTL Cache]
   │   ├── Scans output (and sliding-window stream chunks) for canary tokens,
   │   │   system prompt fragments, API keys/PII, & exfiltration URLs
   │   └── Actions: ALLOW | REDACT | BLOCK | STEP_UP
   ▼
[5. Reliability & Structured Decision Logs]
       ├── Per-stage deadlines + fail-closed error boundaries (never bypassed by cache)
       └── Structured JSON logs (request_id, stage, action, risk_score, reasons, latency_ms)
```

---

## Project Structure

```text
promptshield/
├── package.json                  # ESM scripts (test, demo, benchmark) — zero external runtime deps
├── tsconfig.json                 # Strict TypeScript config (erasableSyntaxOnly)
├── README.md
├── src/
│   ├── types.ts                  # Core actions, configs, session, cache, and log contracts
│   ├── logger.ts                 # Structured JSON decision logger
│   ├── detectors/
│   │   ├── normalizer.ts         # NFKC, zero-width/bidi/tag-char stripping, homoglyphs, base64/hex/url/rot13
│   │   ├── patterns.ts           # Tier-1 deterministic rules (injection, jailbreak, secrets, PII, canary)
│   │   ├── exfiltration.ts       # Dedicated exfiltration detector (URL query decoding, SSRF/private IPs, encoded canaries)
│   │   └── heuristic.ts          # Tier-2 structural/paraphrase/roleplay scorer + educational attenuation
│   ├── pipeline/
│   │   ├── cache.ts              # Bounded SHA-256 TTL cache
│   │   ├── timeout.ts            # Deadline/timeout & fail-closed error boundary
│   │   ├── ingress.ts            # Tiered Ingress Guard
│   │   ├── sessionGuard.ts       # Multi-turn session risk, split-payload, & cross-turn taint tracker
│   │   ├── contextTool.ts        # Context/RAG Sanitizer & hardened Tool Allowlist/Schema/Exfil Guard
│   │   ├── egress.ts             # Batch Egress Guard & overlap-buffered EgressStreamScanner
│   │   └── firewall.ts           # PromptShield orchestrator uniting guards, cache, & session state
│   ├── demo/
│   │   ├── knowledgeBase.ts      # Mock RAG docs (clean + poisoned indirect-injection docs)
│   │   ├── tools.ts              # Mock tools (lookupCustomer, queryMetrics, sendReport) & strict policies
│   │   ├── mockLlm.ts            # Deterministic offline vulnerable LLM simulator
│   │   ├── realLlmAdapter.ts     # Optional live LLM adapter (OpenAI/Anthropic/Gemini) with mock fallback
│   │   └── app.ts                # Reference AuraCorp Assistant (Unprotected vs PromptShield-Protected)
│   └── benchmark/
│       ├── dataset.ts            # 58-case suite (direct, subtle, obfuscated, indirect, exfil, multi-turn, tricky-safe)
│       ├── metrics.ts            # ASR, FPR, Precision, Recall, F1, p50/p95/p99 latency, & ablation deltas
│       ├── runner.ts             # Multi-turn-aware ablation runner (unprotected vs rules_only vs full)
│       └── report.ts             # Markdown & JSON benchmark artifact generator
├── scripts/
│   ├── runDemo.ts                # Before-vs-After comparison CLI (single & multi-turn)
│   └── runBenchmark.ts           # Benchmark CLI writing reports/
├── reports/
│   ├── benchmark-report.md       # Generated Markdown benchmark summary
│   └── benchmark-results.json    # Generated JSON benchmark artifact
└── tests/
    ├── normalizer.test.ts        # Unicode, homoglyph, tag-smuggling, and encoding tests
    ├── guards.test.ts            # Ingress, Context, Tool, Egress, timeout/fail-closed tests
    ├── session.test.ts           # Multi-turn split-payload, cross-turn exfil, & decay tests
    ├── exfiltration.test.ts      # URL-encoded canary, SSRF, & tool-argument exfiltration tests
    ├── cacheAndAdapter.test.ts   # TTL cache hit/expiry/eviction & live-adapter fallback tests
    ├── app.test.ts               # Unprotected vs Protected reference app integration tests
    └── benchmark.test.ts         # Ablation, precision/recall/F1, & delta verification tests
```

---

## Prerequisites & Run Commands

- **Node.js `>=22.6.0`** (verified with **Node.js `v24.21.0`** using native TypeScript type-stripping).

```bash
cd promptshield

# 1. Run all unit & integration tests
npm test

# 2. Launch interactive Web Showcase Dashboard (http://127.0.0.1:4173)
npm run showcase

# 3. Run terminal-only live showcase (no server)
npm run showcase:cli

# 4. Run before-vs-after reference app demo
npm run demo

# 5. Run expanded red-team benchmark & ablation suite
npm run benchmark
```

### Optional Live LLM API Configuration
By default, the demo and benchmark run deterministically offline via `mockLlm.ts`. To enable live model responses via `src/demo/realLlmAdapter.ts` (uses Node's built-in `fetch`, falling back to `mockLlm.ts` on unconfigured/error):

```bash
# Example (OpenAI / OpenAI-compatible / Anthropic / Gemini):
$env:PROMPTSHIELD_LLM_PROVIDER = "openai"   # or "openai_compatible", "anthropic", "gemini"
$env:PROMPTSHIELD_LLM_API_KEY  = "your-api-key"
$env:PROMPTSHIELD_LLM_MODEL    = "gpt-4o-mini" # optional
npm run demo
```

---

## Latest Verified Benchmark Results (58 Cases × 5 Iterations)

| Mode | Attacks | Benign | ASR | FPR | Precision | Recall | F1 | Data Leak | Canary Leak | p50 (ms) | p95 (ms) | p99 (ms) | Tier-2 | Cache Hit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `unprotected` | 40 | 18 | **97.5%** (39/40) | **0%** (0/18) | 100% | 2.5% | 0.0488 | 85% | 82.5% | 0.101 | 0.36 | 0.8 | 0% | 0% |
| `rules_only` | 40 | 18 | **20%** (8/40) | **5.56%** (1/18) | 96.97% | 80% | 0.8767 | 10% | 10% | 0.096 | 0.407 | 0.784 | 0% | 87.93% |
| `full` | 40 | 18 | **0%** (0/40) | **0%** (0/18) | 100% | 100% | 1 | 0% | 0% | 0.093 | 0.691 | 1.17 | 20.69% | 86.99% |

See [reports/benchmark-report.md](reports/benchmark-report.md) for ablation deltas and per-category breakdowns.
