# Rahil Mehta

M.S. Computer Science @ Oregon State University (June 2026).  
I build backend systems, LLM pipelines, and testing tools.

---

### Research

**[Defects4REST](https://github.com/ANSWER-OSU/Defects4REST)** — ICSE 2026, First Author  
A benchmark of 110 real-world REST API defects across 12 open-source projects (Dolibarr, Mastodon, Podman, Kafka-REST, NetBox, and more). Includes single-command Docker deployment, bug-specific environment initialization, and OpenAPI specs per defect. Used to evaluate four automated REST API testing tools over 600 HPC runs on 30 defects; they caught only 10%.

**[AIProbe](https://github.com/ANSWER-OSU/AIProbe)** — AAAI Fall Symposium 2025, Co-First Author  
Differential testing for autonomous agents. Found up to 12x more anomalies than MDPFuzz and CureFuzz across five RL domains, and raised state coverage from 46% to 99.9%.

---

### Open Source Bug Reports

Found and reported bugs in REST API testing tools while running the Defects4REST evaluation campaigns:

| Tool | Issue | Status |
|------|-------|--------|
| [Schemathesis](https://github.com/schemathesis/schemathesis) | [#3377 — `KeyError: 'operationId'` internal crash during stateful link resolution on OpenAPI 3.1.0 specs](https://github.com/schemathesis/schemathesis/issues/3377) | Fixed by maintainer |
| [AutoRestTest](https://github.com/selab-gatech/autoresttest) | [#34 — `KeyError: 'application/xml'` crash in `mutate_values` on converted specs](https://github.com/selab-gatech/autoresttest/issues/34) | Fixed by maintainer |
| [AutoRestTest](https://github.com/selab-gatech/autoresttest) | [#36 — Graph init hangs indefinitely on large specs (Mastodon, SeaweedFS)](https://github.com/selab-gatech/autoresttest/issues/36) | Acknowledged |
| [AutoRestTest](https://github.com/selab-gatech/autoresttest) | [#31 — Value table generation stuck 1hr+ with no output on Podman spec](https://github.com/selab-gatech/autoresttest/issues/31) | Acknowledged |
| [AutoRestTest](https://github.com/selab-gatech/autoresttest) | [#30 — No support for custom API key headers (e.g. `DOLAPIKEY`)](https://github.com/selab-gatech/autoresttest/issues/30) | Feature added |
| [EvoMaster](https://github.com/WebFuzzing/EvoMaster) | [#1400 — `IllegalArgumentException: invalid start or end` crash during Dolibarr testing](https://github.com/WebFuzzing/EvoMaster/issues/1400) | Fixed by maintainer |

---

### Projects

| Project | What it does | Stack |
|---------|-------------|-------|
| [MicroDuck x AIProbe](https://github.com/rahilmehta-dev/microduck-aiprobe) | Failure testing for a robot RL policy in MuJoCo — 1,000 generated tasks, plus a planner that finds which failures were winnable | Python · MuJoCo · AIProbe |
| [ScrollTone](https://github.com/rahilmehta-dev/ScrollTone) | Self-hosted EPUB→audiobook converter — 19 voices, multi-character speaker attribution via local LLM | Python · FastAPI · Kokoro TTS · Ollama · Docker |
| [ShowUp](https://github.com/rahilmehta-dev/ShowUp) | iOS habit tracker — geofence-based auto-completion, Live Activity on Dynamic Island, SwiftData persistence | Swift · SwiftUI · CoreLocation · ActivityKit · SwiftData |
| [FocusFeed](https://github.com/rahilmehta-dev/FocusFeed) | YouTube pre-filter using a local MLX vision model — scores videos by mood before you watch them | Python · FastAPI · MLX · SSE · Apple Silicon |
| [mornin-cli](https://github.com/rahilmehta-dev/mornin-cli) | Morning standup generator from git commits via local LLM | Python · Ollama · CLI |

---

### Stack

Python · C# · ASP.NET Core · FastAPI · REST APIs · Docker · Ollama · LangChain · MongoDB · SQL · Bash · Swift

---

📫 [rahilpiyushmehta@hotmail.com](mailto:rahilpiyushmehta@hotmail.com) · [rahil.online](https://rahil.online) · [LinkedIn](https://linkedin.com/in/Mehta-Rahil)
