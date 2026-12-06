<!-- GROUNDING_AUDIT.md | Vitalia Kit v0.0.1 | 05-12-2026 20:54(GMT-04:00) -->
**GROUNDING_AUDIT.md | Vitalia Kit v0.0.1 | 05-12-2026 20:54(GMT-04:00)**

# 🔎 Auditoria de Grounding P03 — ollama-embeddings-768d-pt-rag

![status](https://img.shields.io/badge/status-PASS-brightgreen?style=flat-square)
![fontes](https://img.shields.io/badge/fontes-13-blue?style=flat-square)
![verificadas](https://img.shields.io/badge/verificadas-100%25-green?style=flat-square)
![cache](https://img.shields.io/badge/cache-90d-informational?style=flat-square)
![HITL](https://img.shields.io/badge/HITL-N%2FA-lightgrey?style=flat-square)
![auditado](https://img.shields.io/badge/auditado-05--12--2026%2020%3A54%20GMT--04-grey?style=flat-square)

> **Vitalia Kit v0.0.1 — Portão Determinístico de Evidências Externas (P03 / D18 / W3C PROV-O).**  
> **Projeto:** `test_concurso` · **Modo de Validação:** `D18` · **Ledger Fonte:** [evidence.jsonl](./evidence.jsonl)  
> **Navegação:** [← Índice de Pesquisas](../README.md) · [🏠 Data Storage (Camada 3)](../../README.md)

---

## 📊 Resumo Executivo da Auditoria

<table>
  <thead>
    <tr>
      <th align="center">Fontes Auditadas</th>
      <th align="center">✅ Verificadas (HTTP 200)</th>
      <th align="center">⚠️ Unverified (D18)</th>
      <th align="center">❌ Inválidas / Expiradas</th>
      <th align="center">🌐 Não Catalogadas</th>
      <th align="center">🛡️ Escalação HITL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>13</strong></td>
      <td align="center"><strong>13</strong></td>
      <td align="center"><strong>0</strong></td>
      <td align="center"><strong>0</strong></td>
      <td align="center"><strong>9</strong></td>
      <td align="center"><strong>N/A</strong></td>
    </tr>
  </tbody>
</table>

---

## 🧭 Cadeia de Proveniência (P03 / P16)

<div align="center">

```mermaid
flowchart LR
    TOP["Tema: ollama-embeddings-768d-pt-rag"] --> LED["evidence.jsonl (13 fontes)"]
    LED --> SRC_1["ollama.com HTTP 200 VERIFIED"]
    SRC_1 --> SNP_1["Snapshot: 2d7f0a978c83.txt"]
    LED --> SRC_2["ollama.com HTTP 200 VERIFIED"]
    SRC_2 --> SNP_2["Snapshot: 1e0609931b1d.txt"]
    LED --> SRC_3["gemma.ai HTTP 200 VERIFIED"]
    SRC_3 --> SNP_3["Snapshot: 9522f704b527.txt"]
    LED --> SRC_4["ollama.com HTTP 200 VERIFIED"]
    SRC_4 --> SNP_4["Snapshot: 09e60cb57537.txt"]
    LED --> SRC_5["huggingface.co HTTP 200 VERIFIED"]
    SRC_5 --> SNP_5["Snapshot: 1a0e6b783e85.txt"]
    LED --> SRC_6["ollama.com HTTP 200 VERIFIED"]
    SRC_6 --> SNP_6["Snapshot: 57ba867a1057.txt"]
    LED --> SRC_7["huggingface.co HTTP 200 VERIFIED"]
    SRC_7 --> SNP_7["Snapshot: b5bf1f51fc45.txt"]
    LED --> SRC_8["ollama.com HTTP 200 VERIFIED"]
    SRC_8 --> SNP_8["Snapshot: f51b0cc867c5.txt"]
    LED --> SRC_9["huggingface.co HTTP 200 VERIFIED"]
    SRC_9 --> SNP_9["Snapshot: 9ab00bd92cee.txt"]
    LED --> SRC_10["ollama.com HTTP 200 VERIFIED"]
    SRC_10 --> SNP_10["Snapshot: 537f196698a8.txt"]
    LED --> SRC_11["huggingface.co HTTP 200 VERIFIED"]
    SRC_11 --> SNP_11["Snapshot: 26159e7ad065.txt"]
    LED --> SRC_12["ollama.com HTTP 200 VERIFIED"]
    SRC_12 --> SNP_12["Snapshot: 942c42ecd680.txt"]
    LED --> SRC_13["raw.githubusercontent.com HTTP 200 VERIFIED"]
    SRC_13 --> SNP_13["Snapshot: ff5b08253975.txt"]
```

</div>

---

## 📑 Tabela de Proveniência e Snapshots

<table>
  <thead>
    <tr>
      <th align="center">#</th>
      <th align="left">Domínio</th>
      <th align="left">URL Auditada</th>
      <th align="center">HTTP</th>
      <th align="center">Snapshot Local</th>
      <th align="center">SHA-256</th>
      <th align="left">Coleta (GMT-04:00)</th>
      <th align="center">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/nomic-embed-text-v2-moe">https://ollama.com/library/nomic-embed-text-v2-moe</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/2d7f0a978c83.txt">./snapshots/2d7f0a978c83.txt</a></td>
      <td align="center"><code>2d7f0a978c83</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/embeddinggemma">https://ollama.com/library/embeddinggemma</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/1e0609931b1d.txt">./snapshots/1e0609931b1d.txt</a></td>
      <td align="center"><code>1e0609931b1d</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td><code>general_web</code></td>
      <td><a href="https://gemma.ai/models/embeddinggemma/">https://gemma.ai/models/embeddinggemma/</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/9522f704b527.txt">./snapshots/9522f704b527.txt</a></td>
      <td align="center"><code>9522f704b527</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/granite-embedding">https://ollama.com/library/granite-embedding</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/09e60cb57537.txt">./snapshots/09e60cb57537.txt</a></td>
      <td align="center"><code>09e60cb57537</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td><code>provedores_de_ia</code></td>
      <td><a href="https://huggingface.co/ibm-granite/granite-embedding-278m-multilingual/raw/main/config.json">https://huggingface.co/ibm-granite/granite-embedding-278m-multilingual/raw/main/config.json</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/1a0e6b783e85.txt">./snapshots/1a0e6b783e85.txt</a></td>
      <td align="center"><code>1a0e6b783e85</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/qwen3-embedding">https://ollama.com/library/qwen3-embedding</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/57ba867a1057.txt">./snapshots/57ba867a1057.txt</a></td>
      <td align="center"><code>57ba867a1057</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td><code>provedores_de_ia</code></td>
      <td><a href="https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/config.json">https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/config.json</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/b5bf1f51fc45.txt">./snapshots/b5bf1f51fc45.txt</a></td>
      <td align="center"><code>b5bf1f51fc45</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/nomic-embed-text">https://ollama.com/library/nomic-embed-text</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/f51b0cc867c5.txt">./snapshots/f51b0cc867c5.txt</a></td>
      <td align="center"><code>f51b0cc867c5</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td><code>provedores_de_ia</code></td>
      <td><a href="https://huggingface.co/nomic-ai/nomic-embed-text-v1.5/raw/main/config.json">https://huggingface.co/nomic-ai/nomic-embed-text-v1.5/raw/main/config.json</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/9ab00bd92cee.txt">./snapshots/9ab00bd92cee.txt</a></td>
      <td align="center"><code>9ab00bd92cee</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/bge-m3">https://ollama.com/library/bge-m3</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/537f196698a8.txt">./snapshots/537f196698a8.txt</a></td>
      <td align="center"><code>537f196698a8</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td><code>provedores_de_ia</code></td>
      <td><a href="https://huggingface.co/BAAI/bge-m3/raw/main/config.json">https://huggingface.co/BAAI/bge-m3/raw/main/config.json</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/26159e7ad065.txt">./snapshots/26159e7ad065.txt</a></td>
      <td align="center"><code>26159e7ad065</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td><code>general_web</code></td>
      <td><a href="https://ollama.com/library/snowflake-arctic-embed2">https://ollama.com/library/snowflake-arctic-embed2</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/942c42ecd680.txt">./snapshots/942c42ecd680.txt</a></td>
      <td align="center"><code>942c42ecd680</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td><code>general_web</code></td>
      <td><a href="https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md">https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md</a></td>
      <td align="center">200</td>
      <td align="center"><a href="./snapshots/ff5b08253975.txt">./snapshots/ff5b08253975.txt</a></td>
      <td align="center"><code>ff5b08253975</code></td>
      <td>05-12-2026 20:54:15(GMT-04:00)</td>
      <td align="center">✅ VERIFIED</td>
    </tr>
  </tbody>
</table>

---

## 🔍 Detalhamento Forense, Domínios & Portão D18

<details>
<summary><strong>📜 Clique para expandir Citações Forenses (<code>literal_quote</code>) e Redirecionamentos</strong></summary>

<br/>

| # | URL Solicitada (`url_requested`) | URL Final (`final_url`) | Citação Literal Verificada (`literal_quote`) | Quote Check |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `https://ollama.com/library/nomic-embed-text-v2-moe` | `https://ollama.com/library/nomic-embed-text-v2-moe` | Supports flexible dimension from 768 to 256 through Matryoshka representation learning | ✅ OK |
| 2 | `https://ollama.com/library/embeddinggemma` | `https://ollama.com/library/embeddinggemma` | This model was trained with data in 100+ spoken languages. | ✅ OK |
| 3 | `https://ai.google.dev/gemma/docs/embeddinggemma` | `https://gemma.ai/models/embeddinggemma/` | Customize your output dimensions from 768 to 128 for speed and storage tradeoffs using Matryoshka Representation Lear... | ✅ OK |
| 4 | `https://ollama.com/library/granite-embedding` | `https://ollama.com/library/granite-embedding` | English, German, Spanish, French, Japanese, Portuguese, Arabic, Czech, Italian, Korean, Dutch, Chinese (Simplified) | ✅ OK |
| 5 | `https://huggingface.co/ibm-granite/granite-embedding-278m-multilingual/raw/main/config....` | `https://huggingface.co/ibm-granite/granite-embedding-278m-multilingual/raw/main/config....` | "hidden_size": 768 | ✅ OK |
| 6 | `https://ollama.com/library/qwen3-embedding` | `https://ollama.com/library/qwen3-embedding` | Embedding Dimension: Up to 4096, supports user-defined output dimensions ranging from 32 to 4096 | ✅ OK |
| 7 | `https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/config.json` | `https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/config.json` | "hidden_size": 1024 | ✅ OK |
| 8 | `https://ollama.com/library/nomic-embed-text` | `https://ollama.com/library/nomic-embed-text` | nomic-embed-text:v1.5 | ✅ OK |
| 9 | `https://huggingface.co/nomic-ai/nomic-embed-text-v1.5/raw/main/config.json` | `https://huggingface.co/nomic-ai/nomic-embed-text-v1.5/raw/main/config.json` | "n_embd": 768 | ✅ OK |
| 10 | `https://ollama.com/library/bge-m3` | `https://ollama.com/library/bge-m3` | Multi-Linguality: It can support more than 100 working languages. | ✅ OK |
| 11 | `https://huggingface.co/BAAI/bge-m3/raw/main/config.json` | `https://huggingface.co/BAAI/bge-m3/raw/main/config.json` | "hidden_size": 1024 | ✅ OK |
| 12 | `https://ollama.com/library/snowflake-arctic-embed2` | `https://ollama.com/library/snowflake-arctic-embed2` | Enabling scalable retrieval through Matryoshka Representation Learning (MRL): | ✅ OK |
| 13 | `https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md` | `https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md` | - `dimensions`: number of dimensions for the embedding | ✅ OK |

</details>

<details>
<summary><strong>⚠️ Clique para expandir Domínios Não Catalogados (<code>general_web</code> — Curadoria 1A)</strong></summary>

<br/>

> **Fluxo 1A:** Os domínios abaixo caíram em `general_web` durante a pesquisa. O `vitalia-researcher` **não** altera `grounding_domains.yaml`; a curadoria HITL (`global` / `local` / `rejected`) ocorre no encerramento via `/vitalia-session-consolidate` (`--action list-pending-domains`).

| Domínio Sugerido | URLs Coletadas | Motivo / Contexto | Status de Curadoria |
| :--- | :--- | :--- | :---: |
| `gemma.ai` | https://gemma.ai/models/embeddinggemma/ | Classificado em `general_web` durante coleta | ⏳ Pendente Curadoria 1A |
| `ollama.com` | https://ollama.com/library/nomic-embed-text-v2-moe, https://ollama.com/library/embeddinggemma, https://ollama.com/library/granite-embedding, https://ollama.com/library/qwen3-embedding, https://ollama.com/library/nomic-embed-text, https://ollama.com/library/bge-m3, https://ollama.com/library/snowflake-arctic-embed2 | Classificado em `general_web` durante coleta | ⏳ Pendente Curadoria 1A |
| `raw.githubusercontent.com` | https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md | Classificado em `general_web` durante coleta | ⏳ Pendente Curadoria 1A |

</details>

<details>
<summary><strong>🛡️ Clique para expandir Verificado vs. Não Verificado & Política D18</strong></summary>

<br/>

- **Política Ativa (D18):** `Retry + Degrade` (default) · `HITL Escalation` em `clinical_safety` / `regulations_compliance` · `Hard Block` em `--strict`.
- **Janela de Validade (Cache):** `90` dias (`GMT-04:00`).

#### ✅ Fontes Verificadas
- ✅ `https://ollama.com/library/nomic-embed-text-v2-moe` (domínio `general_web`, snapshot: `./snapshots/2d7f0a978c83.txt`)
- ✅ `https://ollama.com/library/embeddinggemma` (domínio `general_web`, snapshot: `./snapshots/1e0609931b1d.txt`)
- ✅ `https://gemma.ai/models/embeddinggemma/` (domínio `general_web`, snapshot: `./snapshots/9522f704b527.txt`)
- ✅ `https://ollama.com/library/granite-embedding` (domínio `general_web`, snapshot: `./snapshots/09e60cb57537.txt`)
- ✅ `https://huggingface.co/ibm-granite/granite-embedding-278m-multilingual/raw/main/config.json` (domínio `provedores_de_ia`, snapshot: `./snapshots/1a0e6b783e85.txt`)
- ✅ `https://ollama.com/library/qwen3-embedding` (domínio `general_web`, snapshot: `./snapshots/57ba867a1057.txt`)
- ✅ `https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/config.json` (domínio `provedores_de_ia`, snapshot: `./snapshots/b5bf1f51fc45.txt`)
- ✅ `https://ollama.com/library/nomic-embed-text` (domínio `general_web`, snapshot: `./snapshots/f51b0cc867c5.txt`)
- ✅ `https://huggingface.co/nomic-ai/nomic-embed-text-v1.5/raw/main/config.json` (domínio `provedores_de_ia`, snapshot: `./snapshots/9ab00bd92cee.txt`)
- ✅ `https://ollama.com/library/bge-m3` (domínio `general_web`, snapshot: `./snapshots/537f196698a8.txt`)
- ✅ `https://huggingface.co/BAAI/bge-m3/raw/main/config.json` (domínio `provedores_de_ia`, snapshot: `./snapshots/26159e7ad065.txt`)
- ✅ `https://ollama.com/library/snowflake-arctic-embed2` (domínio `general_web`, snapshot: `./snapshots/942c42ecd680.txt`)
- ✅ `https://raw.githubusercontent.com/ollama/ollama/main/docs/api.md` (domínio `general_web`, snapshot: `./snapshots/ff5b08253975.txt`)

#### ⚠️ Fontes Degradadas (`UNVERIFIED`) ou com Falha
- Nenhuma fonte degradada ou com falha.

#### 🛡️ Alertas de Escalação HITL (Domínios Críticos)
- Nenhum alerta HITL pendente.

</details>

---

<sub>Relatório gerado automaticamente por <code>GroundingAuditRenderer</code> (<code>rendering/grounding_audit_renderer.py</code>) a partir de <a href="./evidence.jsonl"><code>evidence.jsonl</code></a> validado por <code>vitalia_grounding_validator.py --mode evidence</code>.</sub>

