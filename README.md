## LLMBench – Konzept v1.0 (Living Spec)

---

### 0️⃣ Leitprinzipien
| Prinzip | Beschreibung |
|--------|--------------|
| **Ziel** | Vergleichbare Messung lokaler LLM‑Inference‑Performance über macOS (M‑Series) und Linux (Ubuntu/Nobara), CPU‑only & GPU. |
| **Versionierung** | Modelle & Konfigurationen werden gepinnt (Hash/Revision). |
| **Tracks** | Unterschiedliche Backends/Quantisierungen bilden eigene Vergleichsklassen. |
| **Mikro‑ vs. Szenario‑Bench** | Reine Kernel/Decode‑Leistung ≠ reale Chat‑UX. |

---

### 1️⃣ UX‑Design (so entspannt wie möglich)

#### 1.1 Einfacher Normal‑Flow
```bash
llmbench doctor               # prüft HW/OS, findet passende Backends, warnt bei fehlenden Treibern
llmbench run --preset quick   # lädt Referenz‑Modelle (klein + mainstream) & führt Suiten aus
llmbench report               # zeigt Übersicht & speichert JSON‑Reports
```

#### 1.2 Power‑User
```bash
llmbench run --track llama_cpp_gguf_q4 --suite server --concurrency 8
llmbench pull <model-id>
llmbench compare results/*.json
```

#### 1.3 Konfiguration ohne Code‑Änderungen  
Root‑Dateien (YAML) steuern das Verhalten:

* `llmbench.yaml` – Was soll laufen  
* `models.yaml` – Model‑Registry / Referenzmodelle  
* `suites.yaml` (optional) – Workloads  

---

### 2️⃣ Model Registry (Logical Model + Artifacts)

#### 2.1 Struktur
* **Logical Model** – z. B. `Qwen2.5-7B-Instruct`  
* **Artifacts** – konkrete Dateien/Varianten  
  * GGUF q4_k_m (llama.cpp)  
  * HF fp16 (vLLM/Transformers)  
  * AWQ/GPTQ (vLLM quantization)  

#### 2.2 Reproduzierbarkeit
| Feld | Zweck |
|------|------|
| `source` | HF‑Repo / URL / lokaler Pfad |
| `revision` | Commit / Tag |
| `sha256` (optional) | Content‑addressed Cache |
| `license` | Info‑Only |
| **Cache** | Hash‑basiert → identischer Download = identischer Pfad |

---

### 3️⃣ Model‑Kategorien (Parameter‑Buckets)

| Bucket | Parameter‑Bereich | UX‑Bezeichnung |
|--------|-------------------|----------------|
| **Tiny** | ≤ 1 B | – |
| **Small** | > 1 B – 3 B | – |
| **Mainstream** | > 3 B – 8 B | 7 B/8 B |
| **Mid** | > 8 B – 16 B | 13 B/14 B |
| **Large** | > 16 B – 40 B | 32 B/34 B |
| **XL** | > 40 B – 80 B | 70 B/72 B |
| **XXL** | > 80 B | – |

*Buckets dienen nur dem Browsing/UX; echte Vergleichbarkeit erfolgt über Tracks.*

---

### 4️⃣ Tracks (sauberes Benchmarking)

#### 4.1 Beispiele (MVP+)
| Track‑ID | Backend | Format | Quant |
|----------|---------|--------|-------|
| `llama_cpp.gguf.q4` | llama.cpp (CPU/Metal/CUDA) | GGUF | q4 |
| `llama_cpp.gguf.q8` | llama.cpp | GGUF | q8 |
| `vllm.hf.fp16` | vLLM | HF | fp16 |
| `vllm.hf.awq_int4` | vLLM | HF | awq int4 |
| `vllm.hf.gptq_int4` | vLLM | HF | gptq int4 (optional) |

#### 4.2 Track‑Regeln
* Feature‑Toggles, die Performance stark verändern (z. B. speculative decoding, KV‑cache‑Optimierungen) → **entweder** im “Vanilla‑Track”, **oder** in einem eigenen “prod‑optimized”‑Track.  
* So bleiben Äpfel‑mit‑Äpfeln‑Vergleiche möglich.

---

### 5️⃣ Benchmark‑Schichten

| Layer | Fokus | Metriken |
|-------|------|----------|
| **A – Mikrobench** | Kernel‑/Hardware‑Level | `pp_tok_s` (prompt‑throughput), `tg_tok_s` (token‑generation‑throughput), RAM/VRAM‑Peaks |
| **B – Interactive UX Bench** | Streaming‑Erlebnis | TTFT, TPOT, Quantile (p50/p95/p99) |
| **C – Serving/Concurrency Bench** | Skalierung | Durchsatz bei Concurrency 1/4/8/16, Tail‑Latency (p95/p99) |

---

### 6️⃣ Suites (standardisierte Workloads)

| Suite | Prompt‑Tokens | Output‑Tokens | Besonderheit |
|-------|---------------|---------------|--------------|
| **micro** | 512 / 2048 / 8192 | 128 / 512 / 1024 | Roh‑Leistung |
| **chat** | ~1–2 k | 256 | Typische UX |
| **longctx** | 8k / 16k / 32k (wenn Modell unterstützt) | 128 | Kontext‑Kosten + Memory |
| **server** | 512 | 128 | Fixed prompt/output, Concurrency 1/4/8/16 |

**Methodik (für alle Suites)**  
* Warm‑up 1–2 Runs (nicht zählen)  
* N = 5–10 Runs → Report: Median + p95/p99  
* Sampling: deterministisch (`temp=0`), Seed wenn möglich  

---

Hier ist der angepasste Markdown-Block für deine GitHub README-Datei:

```md
---

### 6️⃣.1 Repo-Struktur (MVP, sauber erweiterbar)

```text
/llmbench
  llmbench.yaml          # Was soll laufen (User config)
  models.yaml            # Model Registry (logical models + artifacts)
  tracks.yaml            # Track Definitionen (backend/format/quant + flags)
  suites.yaml            # Workloads (micro/chat/longctx/server)
  /src/llmbench/...
  /results/              # JSON Reports (default output)
  /cache/ (optional)     # nur wenn ihr cache im project wollt (sonst ~/.cache/llmbench)
```

---

### 6️⃣.2 Konfigurationsdateien (Source of Truth)

#### `models.yaml` – Registry (Logical Model + Artifacts)

Ziel: User trägt ein, **was** getestet werden soll; das Tool weiß über Tracks **wie** es das ausführt.

```yaml
schema_version: 1

logical_models:
  - id: ref_tiny
    display_name: "Reference Tiny Model"
    params_b: 1.5
    family: "example-family"
    license: "unknown"
    tags: ["reference", "tiny", "instruct"]

    artifacts:
      - id: ref_tiny_gguf_q4
        backend_compat: ["llama_cpp"]
        format: "gguf"
        quant: "q4"
        ctx: 8192
        source:
          type: "huggingface"
          repo: "ORG/REPO"
          filename: "MODEL.Q4_K_M.gguf"
          revision: "main"      # besser: commit hash oder tag
        sha256: null            # optional aber empfohlen
```

---

#### `tracks.yaml` – Vergleichsklassen (Backend + Format + Quant + Flags)

Ein Track definiert **Backend + Format + Quant + Default-Flags** (Äpfel-mit-Äpfeln).

```yaml
schema_version: 1

tracks:
  - id: llama_cpp.gguf.q4.vanilla
    backend: "llama_cpp"
    accepts_formats: ["gguf"]
    quant: "q4"
    defaults:
      temperature: 0.0
      top_p: 1.0
      top_k: 0
      seed: 42
      stream: true
    backend_flags:
      threads: "auto"
      flash_attn: "auto"
      gpu_layers: "auto"
      mmap: true
      mlock: false
```

---

#### `suites.yaml` – Workloads (token-basiert, reproduzierbar)

Token-Budgets sind fix (keine “Textlänge raten”).

```yaml
schema_version: 1

suites:
  - id: micro
    description: "Kernel-level prompt+decode throughput"
    runs:
      warmup: 1
      repeats: 5
    cases:
      - id: pp_512
        kind: "prompt_processing"
        prompt_tokens: 512
        output_tokens: 0
      - id: tg_512
        kind: "generation"
        prompt_tokens: 64
        output_tokens: 512
```

---

#### `llmbench.yaml` – User-Steuerung (Auswahl + Matrix)

Hier wählt der User: **Modelle/Tags**, **Tracks**, **Suites**.

```yaml
schema_version: 1

selection:
  logical_model_ids: ["ref_tiny", "ref_mainstream"]
  tags_any: ["reference"]

run:
  tracks: ["llama_cpp.gguf.q4.vanilla"]
  suites: ["micro", "chat"]
  output_dir: "./results"
  cache_dir: "~/.cache/llmbench"
  fail_policy:
    on_oom: "skip_case"       # skip_case | skip_model | abort
    on_missing_backend: "skip_track"
  limits:
    max_download_gb: 25
    max_total_runtime_min: 60

report:
  summarize_quantiles: [0.5, 0.95, 0.99]
  include_system_fingerprint: true
```

---

### 6️⃣.3 Matrix-Regeln (wie Runs generiert werden)

**1) Modelle expandieren**

* `selection.logical_model_ids` + `tags_any` → Menge von Logical Models
* pro Logical Model werden **nur Artefakte** berücksichtigt, die zum Track passen:

  * Track `backend` + `accepts_formats` + `quant` müssen kompatibel sein

**2) Runs**
Für jede Kombination:

`(artifact) × (track) × (suite) × (case) × (repeat)`
mit Warmup-Runs davor (nicht zählen).

**3) Einheit

---

### 7️⃣ System‑Metriken & Fingerprints

#### System Fingerprint
* OS, Kernel, CPU, RAM  
* GPU(s), Treiber‑Version, VRAM  
* Power‑Mode / Throttling‑Hinweise (best‑effort)

#### Runtime Fingerprint
* Backend‑Version (llama.cpp commit/flags, vLLM version, torch, CUDA/ROCm)  
* Track‑Flags (z. B. `speculative_decode=off`)  

---

### 8️⃣ Ergebnisformat (JSON, versioniert)

```json
{
  "schema_version": "1.0",
  "run_id": "2026-01-23T14:32:10Z",
  "timestamp": "2026-01-23T14:32:10Z",
  "timezone": "UTC",
  "system_fingerprint": {
    "os": "Ubuntu 22.04",
    "kernel": "5.15.0-78-generic",
    "cpu": "AMD Ryzen 9 7950X",
    "ram_gb": 64,
    "gpu": "NVIDIA RTX 4090",
    "driver": "525.85.12",
    "power_mode": "Performance"
  },
  "runtime_fingerprint": {
    "backend": "llama_cpp",
    "backend_version": "2.1.0",
    "commit": "a1b2c3d",
    "track_flags": ["speculative_decode=off"]
  },
  "model_logical": "Qwen2.5-7B-Instruct",
  "model_artifact": {
    "format": "gguf",
    "quant": "q4_k_m",
    "source": "https://huggingface.co/Qwen/Qwen2.5-7B-Instruct",
    "revision": "v1.0.0",
    "sha256": "3f8e…d9c4"
  },
  "suite": "chat",
  "params": {
    "prompt_tokens": 1500,
    "output_tokens": 256,
    "concurrency": 1,
    "sampling": { "temperature": 0, "top_p": 1, "seed": 42 }
  },
  "metrics": {
    "ttft_ms": { "median": 118, "p95": 132 },
    "tpot_ms_per_token": { "median": 22, "p95": 25 },
    "tokens_per_sec": { "median": 45, "p95": 42 },
    "ram_peak_gb": 12.3,
    "vram_peak_gb": 24.7,
    "power_watts": 210
  },
  "traces": {
    "token_timestamps": [0.118, 0.140, 0.162, …],
    "system_samples": [
      {"time":0.0,"cpu%":5,"gpu%":0,"temp_c":35},
      {"time":0.5,"cpu%":78,"gpu%":92,"temp_c":78}
    ]
  }
}
```

