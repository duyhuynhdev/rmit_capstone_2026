# Capstone Project Specification
## Configurable Blockchain Scam-Detection Chat Assistant
---

## 1. Overview

Build a web-based chat application where a user can ask natural-language questions about a blockchain address:
- A scam check (*"Is 0xABC... a scam?"*)
- An information lookup (*"What's the transaction history of this address?"*)
- A general question (*"What is a rug pull?"*)
  
and receive an appropriate, evidence-backed response.

The app itself does **not** implement any scam-detection model. Instead:

- Users can bring **their own detector** in two ways:
  - (a) wrap it using a provided **API wrapper template**, which requires implementing a single function and gets zero-config integration
  - (b) point at **any existing external detector API** via a generic, mapping-configurable connector.
- **If no detector is configured**, the app falls back to an LLM-based **Scam Checker** agent that reasons directly over fetched on-chain evidence to produce its own detection and explanation. So the app is always usable for scam checks, even before any real detector is wired up.
- The app ships with **built-in native integrations** for the major LLM providers (OpenAI/GPT, Anthropic/Claude, Google/Gemini), plus a generic OpenAI-compatible connector for local/self-hosted models.
- The app ships with **built-in data fetchers** that pull real on-chain context (e.g., contract info, transaction history, token info, liquidity/paired-pool data) so the LLM agents and any connected detector have real evidence to work with, without the user having to build fetchers themselves.
- The pipeline is driven by three LLM-based agents rather than a single fixed prompt:
  - **Business Analyser** that reads the incoming chat message, decides whether it's in scope, classifies the request type, and works out what raw input the user gave and whether a configured detector needs it resolved/enriched first.
  - **Scam Checker** that performs the detection itself via prompting when no external detector is configured
  - **Forensic Investigator** that explains a non-LLM-based *external* detector's raw evidence in plain language (not needed for the Scam Checker, since it explains its own reasoning as it goes).

## 2. Objectives

- Designing a stable internal data contract that decouples the app from external, heterogeneous APIs
- Building both a **zero-config template-based integration path** and a **generic, configuration-driven mapping path** for external services, and understanding the tradeoff between them
- Normalising multiple providers' APIs (OpenAI, Anthropic, Google) that differ in request/response shape behind one common internal interface
- Integrating with real blockchain data APIs (block explorers, DEX/liquidity data)
- Designing an LLM-based task-routing agent that classifies intent and request type, extracts structured input from unstructured text, and decides what downstream work is needed
- **Designing distinct, task-appropriate system prompts for each of the three LLM agents** (Business Analyser, Scam Checker, Forensic Investigator). Each of them has a different job (routing/extraction vs. direct evidence-based judgment vs. explaining someone else's output), and a prompt that works well for one will generally not transfer directly to another
- Handling multi-modal chat input (text (default), file attachments (contract, screenshot, addresses list (CSV), and voice)
- Prompt construction and structured-output handling
- Building a usable, simple full-stack chat application

## 3. Scope

### 3.1 In scope

| Feature | Description |
|---|---|
| **Detector API Wrapper Template** | A downloadable starter kit that lets a user wrap their own detection algorithm and expose it as a compliant detector API with minimal effort (implement one function) |
| **Generic Detector Connector** | For detectors *not* built from the template: user configures an endpoint URL, HTTP method, auth (e.g. API key header), a request template mapping the resolved input into the detector's expected request body, and a response mapping (field paths, an enum value-remapping table, and one level of array mapping for evidence) that translates the detector's native response shape into the internal `DetectionResult` schema |
| **Built-in LLM Providers** | Native adapters for OpenAI (GPT), Anthropic (Claude), and Google (Gemini), plus a generic OpenAI-compatible connector for local/self-hosted models |
| **Built-in Data Fetchers** | Contract info, transaction history, token info, and liquidity/paired-pool info, plus input-resolution fetchers (e.g. tx hash → involved addresses), invoked conditionally by the Business Analyser rather than unconditionally on every query |
| **Business Analyser Agent (LLM)** | Reads the chat message, checks whether it's in scope, and classifies the **request type** (`scam_check`, `address_info`, or `general_question`). For `scam_check`, it extracts the raw input/type and checks whether a detector is configured, triggering fetchers as needed either way. For `address_info`, it determines which specific info fields are being asked for and triggers only those fetchers. For `general_question`, answers directly with no fetch/detector involved |
| **Scam Checker Agent (LLM)** | Used for `scam_check` requests **only when no detector is configured**. Reasons directly over the fetched `AddressContext` to produce a `DetectionResult` and its own plain-language explanation, without any external detector call |
| **Forensic Investigator Agent (LLM)** | Used for `scam_check` requests **only when a configured external detector is used and it is not LLM-based**. This agent will analyse the detector's structured evidence and produce the plain-language explanation shown in the chat |
| **Multi-modal Chat UI** | Text input (required), file attachment and voice input (**only if time allows**) |
| **Pipeline** | See §4 for the full agent-driven flow, branched by request type and by whether a detector is configured |
| **Prompt strategy (minimum 2)** | `zero_shot` (default) and at least one of `chain_of_thought` or `few_shot`, applied to all, the Business Analyser task analysis step, the Scam Checker's detection step and the Forensic Investigator's explanation step |
| **Evidence display** | For `scam_check` responses, the chat shows the detection, confidence, and evidence items (whether from a detector or from the Scam Checker), not just LLM prose |

### 3.2 Explicitly out of scope

- Implementing or training any actual detection *model* yourself (the Scam Checker's prompted reasoning is in scope; a trained classifier is not)
- RAG / retrieval-augmented generation
- Self-consistency (N-sample majority voting) 
- Multi-detector ensembles/comparison view
- User accounts, authentication, production hardening
- Multi-chain logic beyond passing a `chain` string through and supporting Ethereum concretely (other EVM chains as a stretch goal)
- A full plugin/container loading system: detector integration is via HTTP (template or generic), not installable code plugins
- Voice input is optional/stretch, not a baseline requirement, do not let it block the core pipeline
- Deep natural language understanding (NLU) for `general_question`. Instead, a direct, ungrounded LLM answer is sufficient. Retrieval-grounded answers are future work (RAG)

## 4. System Architecture (reduced)

```mermaid
flowchart TD
    UI["Chat UI
    (text / file / voice*)"] --> BA1

    BA1["Business Analyser (LLM):
    is this an in-scope
    blockchain-related query?"]
    BA1 -->|"no"| RESP1["Respond directly
    (out of scope, no pipeline)"]
    RESP1 --> UI

    BA1 -->|"yes"| BA2["Business Analyser:
    classify request type"]

    BA2 -->|"general_question"| GQ["Business Analyser:
    answer directly —
    no fetch, no detector"]
    GQ --> UI

    BA2 -->|"address_info"| BA2a["Business Analyser:
    determine which info
    fields are requested"]
    BA2a --> FET1["Fetchers:
    only the fields requested"]
    FET1 --> RESP3["Format + return info directly"]
    RESP3 --> UI

    BA2 -->|"scam_check"| BA3["Business Analyser:
    extract raw input + type;
    is a detector configured?"]

    BA3 -->|"yes"| BA3a["look up detector's
    required_input_type"]
    BA3 -->|"no"| SC0["Scam Checker needs
    full AddressContext"]

    BA3a --> BA4{"raw input type ==
    required input type?"}
    SC0 --> BA4

    BA4 -->|"no"| FET2["Fetchers:
    resolve/enrich input"]
    FET2 --> ROUTE
    BA4 -->|"yes"| ROUTE

    ROUTE{"was a detector
    configured?"}

    ROUTE -->|"yes"| DET["Detector Connector
    (template or generic mode)"]
    DET --> DETCHECK{"is the detector
    LLM-based?"}
    DETCHECK -->|"yes"| RESP2["Format response
    (detector explains itself)"]
    DETCHECK -->|"no"| FI["Forensic Investigator (LLM):
    explain the detector's evidence"]
    FI --> RESP2

    ROUTE -->|"no"| SC["Scam Checker (LLM):
    reason over AddressContext,
    produce detection + explanation"]
    SC --> RESP2

    RESP2 --> UI
```

\* Voice input is optional. The core pipeline must work with text (and optionally a file attachment) alone.

**Flow summary:**

1. **Business Analyser - domain check.** Decides whether the message is blockchain-related at all. If not, it responds directly and no further pipeline runs.
2. **Business Analyser - request-type classification.** Classifies as `scam_check`, `address_info`, or `general_question` (see v0.4 behavior, unchanged).
3. **`scam_check` branch - task definition.** Extracts the raw input and its type, then checks whether a detector is currently configured/selected.
   - **Detector configured:** looks up its `required_input_type`.
   - **No detector configured:** the Scam Checker will need the full `AddressContext`, so this is treated the same as `required_input_type = address_with_context` for the purposes of the next step.
4. **Conditional fetch.** If the raw input type doesn't match what's required, the appropriate fetcher(s) run; otherwise fetching is skipped.
5. **Route on detector presence.**
   - **Detector configured:** call it as before. If it's LLM-based, use its own output directly; if not, hand its evidence to the Forensic Investigator for explanation.
   - **No detector configured:** call the **Scam Checker** directly with the `AddressContext`. It produces its own `DetectionResult` *and* explanation together. The Forensic Investigator is not invoked in this path, since the Scam Checker already reasons about and explains its own findings.

## 5. Data Contracts

### 5.1 Business Analyser Output (Task definition)

```json
{
  "in_scope": true,
  "request_type": "scam_check",
  "raw_input": { "type": "token_name", "value": "PepeCoin" },
  "chain": "ethereum",
  "selected_detector": "template_detector_1",
  "detector_configured": true,
  "required_input_type": "address_with_context",
  "needs_resolution": true,
  "resolution_plan": ["token_name_resolver_fetcher"]
}
```

```json
// scam_check with no detector configured and falls back to the Scam Checker
{
  "in_scope": true,
  "request_type": "scam_check",
  "raw_input": { "type": "address", "value": "0xABC..." },
  "chain": "ethereum",
  "selected_detector": null,
  "detector_configured": false,
  "required_input_type": "address_with_context",
  "needs_resolution": false,
  "resolution_plan": []
}
```

`selected_detector: null` / `detector_configured: false` is what triggers the Scam Checker fallback path in §4. The `address_info` and `general_question` examples from v0.4 are unchanged and omitted here for brevity.

If `in_scope` is `false`, the pipeline stops immediately and the Business Analyser's own text response is returned directly. If raw input resolution is ambiguous, the app asks a clarifying question rather than guessing, for both `scam_check` and `address_info`.

### 5.2 Scam Checker Output

Structurally identical to a `DetectionResult` from an external detector, plus the explanation text produced in the same call rather than in a separate step:

```json
{
  "label": "scam",
  "risk_type": "rug_pull",
  "confidence": 0.68,
  "evidence": [
    { "description": "Liquidity dropped 95% within an hour of pool creation", "weight": 0.7 },
    { "description": "Contract source is unverified", "weight": 0.4 }
  ],
  "explanation": "This address shows strong signs of a rug pull: ...",
  "reasoning_trace": "optional — populated when the chain_of_thought strategy is used"
}
```

### 5.3 AddressContext (built by the fetchers)

```json
{
  "chain": "ethereum",
  "address": "0x...",
  "queried_at": "2026-07-10T04:00:00Z",
  "contract": {
    "is_contract": true,
    "bytecode": "0x...",
    "abi": [ ],
    "verified_source": true,
    "creation_tx": "0x...",
    "creator": "0x..."
  },
  "tx_history": [
    { "hash": "0x...", "from": "0x...", "to": "0x...", "value": "0.5", "timestamp": "...", "method": "transfer" }
  ],
  "tokens": [
    { "symbol": "USDT", "contract_address": "0x...", "balance": "500.0", "decimals": 6 }
  ],
  "liquidity": [
    { "pool_address": "0x...", "dex": "uniswap_v2", "token_pair": ["WETH", "TOKENX"], "liquidity_usd": 12000.0,
      "liquidity_events": [ { "type": "remove", "timestamp": "...", "amount_usd": 11500.0 } ] }
  ],
  "fetcher_provenance": {
    "contract_fetcher": { "fields": ["contract"], "fetched_at": "..." },
    "tx_history_fetcher": { "fields": ["tx_history"], "fetched_at": "..." },
    "token_fetcher": { "fields": ["tokens"], "fetched_at": "..." },
    "liquidity_fetcher": { "fields": ["liquidity"], "fetched_at": "..." }
  }
}
```

For `address_info` requests, only the fetchers matching `requested_fields` populate this structure. For `scam_check` requests routed to the Scam Checker, the full structure is populated (all four fetchers run).

### 5.4 Fetchers (minimum required set)

| Fetcher | Purpose | Suggested data source |
|---|---|---|
| **Contract fetcher** | Bytecode, ABI (if verified), creator, creation tx | Etherscan API (`getabi`, `getsourcecode`, contract creation endpoints) |
| **Transaction history fetcher** | Recent transactions in/out | Etherscan API (`txlist`) |
| **Token info fetcher** | Token balances and metadata held by the address | Etherscan API (`tokentx`, token balance endpoints) or a token metadata API |
| **Liquidity / paired-pool fetcher** | DEX pool pairing, liquidity depth, recent add/remove events | DexScreener API (no key required, good for a capstone) or a Uniswap subgraph query |
| **Tx-hash resolver fetcher** | Given a tx hash, look up the transaction and extract the address(es) involved | Etherscan API (`gettransactionbyhash`) |
| **Token-name resolver fetcher** | Given a token name/symbol, resolve to a contract address (best-effort — flag ambiguous matches rather than guessing) | Etherscan token search or a token list API (e.g. CoinGecko) |

The Business Analyser only triggers the fetchers actually needed: 
- For `scam_check`, the resolver fetchers when the raw input type doesn't already match what's required, and the context fetchers whenever `required_input_type` is `address_with_context` (always true when falling back to the Scam Checker)
- For `address_info`, only the fetchers matching the requested fields. Each fetcher should still be independently callable and independently failable. Populate `fetcher_provenance` so it's clear which fetcher supplied which field, and when.

**Rate limiting / caching:** free-tier block explorer APIs are rate-limited. Cache fetch results per address for a short TTL (e.g. 5-10 minutes) to avoid re-fetching on every follow-up chat message about the same address.

### 5.5 Detector Connector configuration

Both integration modes carry two additional fields, the Business Analyser and pipeline, which depend on:

- `required_input_type`: `address` (raw address/chain only — the detector does its own on-chain lookups internally) or `address_with_context` (needs the full `AddressContext` built by the fetchers)
- `is_llm_based`: `true`/`false`  - whether the detector already reasons over evidence and produces its own natural-language rationale (skips the Forensic Investigator step) or returns purely structured output that needs external explanation

If **no** Detector Connector is configured at all, the pipeline routes to the Scam Checker instead.

**Template mode:**

```yaml
name: "MyTemplateDetector"
mode: template
endpoint: "http://localhost:9000/detect"
required_input_type: address_with_context
is_llm_based: false
```

**Generic mode:**

```yaml
name: "ExampleScamDetector"
mode: generic
endpoint: "https://api.example.com/v1/check"
method: POST
required_input_type: address
is_llm_based: false
auth:
  type: header
  header_name: "Authorization"
  value_template: "Bearer {api_key}"
  api_key: "..."
request:
  body_template:
    target_address: "{{ address }}"
    network: "{{ chain }}"
response_mapping:
  label: "$.result.detection"
  label_value_map: { "SCAM": "scam", "CLEAN": "not_scam", "UNKNOWN": "insufficient_evidence" }
  risk_type: "$.result.category"
  confidence: "$.result.score"
  evidence_list_path: "$.result.reasons"
  evidence_item:
    description: "$.text"
    weight: "$.severity"
```

### 5.6 Detector API Wrapper Template

This is a **downloadable starter project** (a separate small repo/folder students distribute, e.g. `detector-template/`) that lets someone wrap an arbitrary detection algorithm with minimal integration work.

**What the template provides out of the box:**
- A minimal web server (e.g. FastAPI) already wired to accept `POST /detect` with an `AddressContext` JSON body and return a `DetectionResult` JSON body
- A single stub function the user must implement:

```python
# detector.py — the ONLY file a template user needs to edit
from schema import AddressContext, DetectionResult

def detect(context: AddressContext) -> DetectionResult:
    """
    Implement your detection algorithm here.
    `context` already contains contract info, tx history, token info,
    and liquidity data fetched by the platform (if required_input_type
    is address_with_context).
    Return a DetectionResult with label, risk_type, confidence, and evidence.
    """
    # Example placeholder logic:
    return DetectionResult(
        label="insufficient_evidence",
        risk_type="unknown",
        confidence=0.0,
        evidence=[],
    )
```

- A `requirements.txt`, a `README.md` with run instructions (`pip install -r requirements.txt && python app.py`), and a working example implementation (a simple heuristic, e.g. flagging contracts with no verified source + recent full liquidity removal) so template users have a concrete reference.
- Shared `schema.py` defining `AddressContext` and `DetectionResult` as Pydantic models, kept in sync with the main app's schema. This is what guarantees zero-config integration: a template-based detector's output already matches the internal schema exactly, so no response-mapping config is needed for it.

### 5.7 LLM Provider configuration

Common internal interface regardless of provider, used by all three agents:

```
generate(system_prompt, messages, temperature, max_tokens) -> LLMResponse { text, raw_response }
```

`temperature` controls how deterministic vs. varied the model's output is: `0` is the most focused/repeatable (roughly "always pick the most likely next word"), while higher values (up to ~1-2 depending on provider) let the model take more varied, less predictable paths. For this domain, low-to-moderate temperature (0.2-0.4) is recommended — scam detections and explanations should be consistent and grounded in the evidence, not creative. `max_tokens` simply caps how long the model's response can be, to control cost/latency and avoid runaway output.

**The `temperature`/`max_tokens` values shown in the examples below are illustrative only, not prescribed settings.** Students must determine suitable values for each agent through their own testing. The right setting can differ per agent (e.g. the Business Analyser's structured extraction task may tolerate a lower temperature than the Scam Checker's more open-ended reasoning) and per provider (the same numeric value doesn't necessarily behave identically across OpenAI, Anthropic, and Gemini). Part of the deliverable is justifying the chosen values, not just copying the example numbers.

Four selectable provider types:

```yaml
# Native OpenAI
provider: openai_native
api_key: "..."
model: "gpt-5.2"          # verify current model name at integration time
temperature: 0.3
max_tokens: 800

# Native Anthropic
provider: anthropic_native
api_key: "..."
model: "claude-sonnet-4-6"
temperature: 0.3
max_tokens: 800
# Note: Anthropic's API takes system prompt as a separate top-level field,
# not as a "system" message in the messages array — the adapter must handle this.

# Native Gemini
provider: gemini_native
api_key: "..."
model: "gemini-2.5-flash"   # verify current model name at integration time
temperature: 0.3
max_tokens: 800
# Note: Gemini's API uses different role names and a different request
# structure (generateContent) — the adapter must translate to/from it.

# Generic OpenAI-compatible (local models)
provider: openai_compatible
base_url: "http://localhost:11434/v1"
api_key: "not-needed"
model: "llama3.1"
temperature: 0.3
max_tokens: 800
```

Students implement one adapter per provider type, each translating the common `generate(...)` call into that provider's actual request format and translating the response back into the common `LLMResponse` shape. **Each of the three agent roles — Business Analyser, Scam Checker, Forensic Investigator — can be independently assigned to the same or different LLM backends/providers**, and each needs its own system prompt designed for its specific job:

| Agent | Task | Prompt design considerations |
|---|---|---|
| **Business Analyser** | Domain gating, request-type classification, structured input extraction | Needs to reliably output structured fields (JSON), not prose; benefits from explicit examples of each request type and each raw input type; should be conservative about guessing raw input type when ambiguous |
| **Scam Checker** | Direct evidence-based scam judgment when no detector is configured | Needs to reason carefully over `AddressContext`, cite specific evidence for its detection, and avoid overstating confidence; a good candidate for the `chain_of_thought` prompt strategy given the reasoning load |
| **Forensic Investigator** | Explaining an *external* detector's structured evidence in plain language | Should stay faithful to the detector's own confidence and evidence — its job is translation and clarity, not re-judging the case; should not contradict or "correct" the detector's detection |

**Model names and API details for each provider should be verified at implementation time**, not assumed from this spec, since they change.

## 6. Functional Requirements

| ID | Requirement |
|---|---|
| FR1 | Chat UI accepts text input (required) and file attachments (in scope); voice input is optional/stretch |
| FR2 | Business Analyser (LLM) evaluates every incoming message and determines whether it is an in-scope blockchain-related request; out-of-scope messages are answered directly without invoking the detection pipeline |
| FR3 | Business Analyser classifies in-scope requests into `scam_check`, `address_info`, or `general_question` |
| FR4 | `general_question` requests are answered directly by the Business Analyser's LLM call, with no fetcher or detector involvement |
| FR5 | `address_info` requests are resolved by determining which specific fields are being asked about and triggering only the matching fetcher(s); the response is formatted and returned directly, with no detector or Forensic Investigator call |
| FR6 | `scam_check` requests extract the raw input and its type (address, contract, token name, tx hash, etc.) from the message text and any attached file |
| FR7 | For `scam_check` requests, the Business Analyser checks whether a detector is currently configured; if one is, it looks up its `required_input_type`; if not, `required_input_type` is treated as `address_with_context` |
| FR8 | For `scam_check` requests, the Business Analyser compares the raw input type against the required input type; if they differ, it triggers the appropriate resolver/context fetcher(s) before proceeding; if they match, fetching is skipped |
| FR9 | If input resolution is ambiguous (e.g. a token name matching multiple contracts), the app asks a clarifying question rather than guessing, for both `scam_check` and `address_info` |
| FR10 | Fetcher failures are isolated — one fetcher failing doesn't block the pipeline; partial context is still usable |
| FR11 | Fetch results are cached per address for a short TTL to reduce redundant external API calls |
| FR12 | User can create, edit, and delete Detector Connector configs, selecting `template` or `generic` mode, and setting `required_input_type` and `is_llm_based` |
| FR13 | A working, documented Detector API Wrapper Template is provided as a separate downloadable project, with a single function stub to implement and a working example detector included |
| FR14 | User can create, edit, and delete LLM Backend configs, selecting from `openai_native`, `anthropic_native`, `gemini_native`, or `openai_compatible`, and independently assign backends to the Business Analyser, Scam Checker, and Forensic Investigator roles |
| FR15 | **If a detector is configured** for a `scam_check` request, the app calls it with the resolved input, maps/validates the response into `DetectionResult`, and handles failures/timeouts gracefully |
| FR16 | For a configured detector, if `is_llm_based` is `false`, the Forensic Investigator agent is invoked to build a prompt (using the selected strategy) and explain the detector's evidence; if `true`, the detector's own output is used directly |
| FR17 | **If no detector is configured** for a `scam_check` request, the Scam Checker agent is invoked directly with the fetched `AddressContext`, using the selected prompt strategy, and produces its own `DetectionResult` and explanation in one step; the Forensic Investigator is not invoked in this path |
| FR18 | `scam_check` chat responses display the final explanation, the underlying detection/confidence/risk_type, and the evidence list, and clearly indicate whether the result came from a configured detector or from the Scam Checker's own reasoning |
| FR19 | If a detector or the Scam Checker returns `insufficient_evidence`, or required input could not be resolved, this is shown clearly rather than hidden or glossed over |
| FR20 | Each of the three LLM agents has its own dedicated system prompt, designed for its specific task (see §5.7 table) — a single shared prompt across all three is not acceptable |
| FR21 | All configs (API keys especially) are stored server-side, never exposed to the frontend/browser |

## 7. Suggested Tech Stack

- **Backend:** Python + FastAPI
- **Fetchers:** `requests`/`httpx` against Etherscan API (contract, tx history, token data, tx-hash resolution — free tier API key) and DexScreener API (liquidity/pool data — no key required)
- **LLM adapters:** official `openai`, `anthropic`, and `google-genai` Python SDKs recommended over raw HTTP where available, to reduce boilerplate and keep up with API changes
- **Detector template:** FastAPI + Pydantic, packaged as its own minimal repo/folder separate from the main app
- **Frontend:** simple React app or plain HTML/JS with fetch calls; file attachment via a standard file input; voice input (if attempted) via the browser's Web Speech API or a hosted speech-to-text call — keep this isolated so it can be dropped without affecting the rest of the pipeline if time runs short
- **Storage:** local SQLite or JSON file for connector/backend configs; no need for a full database design
- **Mock detector service:** still recommended (built using the template itself — a good way to validate the template works) so the demo doesn't depend on third-party API uptime, and so the Scam Checker fallback path and the configured-detector path can both be demonstrated

## 8. Milestones

1. **Fetchers** — contract, tx history, token, liquidity, and the two resolver fetchers (tx-hash, token-name) working against real APIs; caching and partial-failure handling
2. **Detector API Wrapper Template** — standalone template project with schema, stub function, example implementation, and README; validated by building one working example detector from it
3. **Detector Connector (both modes)** — template-mode and generic-mode connectors working, including `required_input_type` and `is_llm_based` config
4. **LLM Provider adapters** — at least OpenAI and Anthropic native adapters working end-to-end; Gemini and the generic OpenAI-compatible connector as the remaining coverage
5. **Business Analyser agent — domain check + request-type classification** — correctly routes messages into `scam_check`, `address_info`, `general_question`, and out-of-scope
6. **`general_question` and `address_info` branches** — simpler than `scam_check`, and a good early end-to-end proof that the Business Analyser routing works
7. **Scam Checker agent (no-detector fallback)** — working end-to-end against real `AddressContext` data; good to build *before* the configured-detector path, since it exercises the full `scam_check` flow with fewer moving parts
8. **Detector-configured `scam_check` path + Forensic Investigator** — conditional invocation based on `is_llm_based`, using a template or generic detector
9. **Prompt strategies for Scam Checker and Forensic Investigator** — zero_shot + one additional strategy for each
10. **Chat UI + full pipeline integration** — everything wired together, evidence displayed in-chat, file attachment supported, and the UI clearly distinguishes detector-sourced vs. Scam-Checker-sourced results
