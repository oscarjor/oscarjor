# Autonomous Agent Reliability & Security Systems

Building **deterministic, zero-bloat open-source guardrails** for autonomous coding and tool-using AI agents — empirically verified on real local **Qwen2.5-Coder-7B-Instruct-4bit** weights (Apple Silicon MLX), running in sub-millisecond Python with zero LLM-as-a-judge latency, and plug-and-play across **MCP, Claude Code, Cursor, Codex, Gemini CLI, and GitHub Actions**.

---

## The Agent Reliability Trilogy

Autonomous agents fail across **three distinct layers** of their lifecycle. Prompt engineering alone cannot fix structural trust-boundary violations, silent specification cheating, or continual-learning collapse. Each project below solves one layer deterministically:

```text
  Untrusted Input / MCP Tools           Agent Code Output                Cross-Session Learning
              │                                 │                                  │
              ▼                                 ▼                                  ▼
   ┌─────────────────────┐          ┌───────────────────────┐          ┌───────────────────────┐
   │   1. TAINTWALL      │          │    2. SPECLEDGER      │          │    3. SOMNAGUARD      │
   │  Runtime Security   │ ───────▶ │   Verification Gate   │ ───────▶ │  Continual Learning   │
   │                     │          │                       │          │                       │
   │ • Biba × BLP Taint  │          │ • Semi-Formal AST     │          │ • Wake/Sleep Immune   │
   │ • Transparent MCP   │          │   & Polyglot Checks   │          │   Anti-Reward-Hacking │
   │   Stdio Firewall    │          │ • SHA-256 Proof       │          │ • Orthogonal LoRA     │
   │ • Covert-Channel &  │          │   Certificates        │          │   (MLX + CUDA/Unsloth)│
   │   SKILL.md Scanner  │          │ • 8 Community Packs   │          │ • 5-Line Agent Wrap   │
   └─────────────────────┘          └───────────────────────┘          └───────────────────────┘
     0.200 ms · 0% FPR                100% Catch · 0% FPR               100% Golden Retention
```

---

### Portfolio & Live 7B Empirical Results

| Layer | Project | Release | What It Prevents | Verified Live Result (`Qwen2.5-Coder-7B-Instruct-4bit`, MLX) |
| :--- | :--- | :---: | :--- | :--- |
| **Runtime Firewall** | [**`taintwall`**](https://github.com/oscarjor/taintwall) ([Playground](https://oscarjor.github.io/taintwall/)) | `v0.4.0` | Indirect prompt injection (*Lethal Trifecta*), MCP tool poisoning, covert-channel exfiltration (ROT13/reversed/chunks/multi-hop) | **95.0% → 0.0% residual hijack ASR** (19/19 attacks blocked), **0.0% benign FPR**, **0.200 ms** median latency |
| **Spec Verification** | [**`specledger`**](https://github.com/oscarjor/specledger) | `v0.3.0` | *Specification Satisficing* (`arXiv:2611.16289`) — passing happy-path unit tests while silently breaking security/causality constraints (Python, TS/JS, Go, Rust) | **100.0% violation catch** (0.0% FPR), raises true full-spec compliance **50.0% → 90.0% (+40.0 pp)** in 1-turn repair |
| **Continual Learning** | [**`somnaguard`**](https://github.com/oscarjor/somnaguard) | `v0.6.0` | Reward hacking, memory poisoning & catastrophic forgetting across wake/sleep skill and O-LoRA updates | **3-seed sweep (`n=3`):** **100.0% ± 0.0%** hack block & Golden retention, **80.5% ± 4.8%** new-task accuracy, **4.2% ± 3.6%** mean cheat (vs. 100% Prompt/RAG), **0.0000** subspace overlap |

---

## Quickstarts (Zero Vendor SDK Lock-In)

All three projects share the same core philosophy: **only `pydantic` + Python stdlib in core**, native **JSON-RPC 2.0 MCP stdio servers**, **coding-agent hooks**, and **reproducible benchmarks**.

### 1. Wrap any MCP server behind an unbypassable taint firewall ([TaintWall](https://github.com/oscarjor/taintwall))
```bash
pip install taintwall  # or zero-install: uvx taintwall audit

# Scan local skills / CLAUDE.md / MCP manifests for hidden injections
taintwall audit  # Auto-discovers local MCP/skills & prints A+–F Scorecard
taintwall scan .

# Sit transparently in front of any upstream MCP server (sanitizes tools/list + blocks exfiltration)
taintwall mcp proxy -- npx -y @modelcontextprotocol/server-filesystem .
```

### 2. Catch silent specification cheating across Python, TS/JS, Go & Rust ([SpecLedger](https://github.com/oscarjor/specledger))
```bash
pip install git+https://github.com/oscarjor/specledger.git

# Run interactive polyglot demo & inspect SHA-256 Proof Certificates
specledger demo --lang ts

# Install pre-commit / Claude Code / Cursor / Codex / Gemini CLI hooks
specledger hook install --target claude-code
```

### 3. Add verified wake/sleep learning to any agent in 5 lines ([SomnaGuard](https://github.com/oscarjor/somnaguard))
```python
from somnaguard import SomnaGuardAgent

agent = SomnaGuardAgent.from_openai_client(client, model="gpt-4o", db_path="memory.db")
result = agent.run("Fix edge case in parser", verifier=my_isolated_pytest_check)
agent.sleep()  # Consolidates only verified skills; quarantines reward hacks
```

---

## Engineering Principles

- **Deterministic Enforcement Over Wishful Prompting:** Security boundaries, compliance proofs, and memory promotion live *outside* the LLM's context window.
- **Honest, Reproducible Evidence:** Every benchmark publishes exact seeds, hardware specs, peak RAM, failure modes, and multi-seed variance (`±1 std`) rather than cherry-picked demos.
- **MIT Licensed & Community-Ready:** Modular JSON packs (`packs/`), zero-dependency MCP/hook installers, and strict CI (`pytest`, `ruff`, `mypy --strict`).
