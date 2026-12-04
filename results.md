# OpenAI-compatible API speed benchmark

- **Date:** 2026-12-05 01:51:00
- **Runs per benchmark:** 2 (+1 warmup, not counted)
- **Concurrency:** 2
- **Streaming:** no  ·  **max_tokens:** 10240  ·  **temperature:** 0
- **Image:** image.png (1769 KB), prompt from img-sample.json
- **Host:** Darwin 27.2.0, Python 3.13.2
- **Total time:** 95.4s

## Overview — median latency (ms)

| API | Model | Function / tool calling | Structured output | Image to Markdown |
|---|---|---:|---:|---:|
| Qwen (Vast AI) | `Qwen4-35B-A3B` | 1,064 | 1,876 | 12,099 |
| Qwen (Alibaba) | `qwen4-max` | 2,013 | 2,012 | 19,541 |

## Function / tool calling

| # | API | Model | OK | p50 ms | mean ms | p95 ms | min ms | max ms | TTFT p50 ms | TTFT p95 ms | gen tok/s | e2e tok/s | out tok | in tok | req/s |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Qwen (Vast AI) | `Qwen4-35B-A3B` | 2/2 | 1,064 | 1,064 | 1,298 | 803 | 1,324 | – | – | 45.0 | 45.0 | 45 | 295 | 1.51 |
| 2 | Qwen (Alibaba) | `qwen4-max` | 2/2 | 2,013 | 2,013 | 2,450 | 1,527 | 2,499 | – | – | 22.1 | 22.1 | 42 | 295 | 0.80 |

**Fastest (p50):** Qwen (Vast AI) `Qwen4-35B-A3B` — 1,064 ms

## Structured output

| # | API | Model | OK | p50 ms | mean ms | p95 ms | min ms | max ms | TTFT p50 ms | TTFT p95 ms | gen tok/s | e2e tok/s | out tok | in tok | req/s |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Qwen (Vast AI) | `Qwen4-35B-A3B` | 2/2 | 1,876 | 1,876 | 2,307 | 1,398 | 2,355 | – | – | 44.5 | 44.5 | 78 | 86 | 0.85 |
| 2 | Qwen (Alibaba) | `qwen4-max` | 2/2 | 2,012 | 2,012 | 2,226 | 1,774 | 2,250 | – | – | 45.5 | 45.5 | 92 | 209 | 0.89 |

**Fastest (p50):** Qwen (Vast AI) `Qwen4-35B-A3B` — 1,876 ms

## Image to Markdown (text extraction + captions)

| # | API | Model | OK | p50 ms | mean ms | p95 ms | min ms | max ms | TTFT p50 ms | TTFT p95 ms | gen tok/s | e2e tok/s | out tok | in tok | req/s |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Qwen (Vast AI) | `Qwen4-35B-A3B` | 2/2 | 12,099 | 12,099 | 14,302 | 9,650 | 14,547 | – | – | 50.9 | 50.9 | 591 | 4495 | 0.14 |
| 2 | Qwen (Alibaba) | `qwen4-max` | 2/2 | 19,541 | 19,541 | 21,807 | 17,024 | 22,058 | – | – | 34.4 | 34.4 | 658 | 7231 | 0.09 |

**Fastest (p50):** Qwen (Vast AI) `Qwen4-35B-A3B` — 12,099 ms

## Metric notes

- **Latency**: request sent → full response received, successful requests only.
- **TTFT**: time to first streamed content, reasoning or tool-call token (streaming only).
- **gen tok/s**: output tokens ÷ (latency − TTFT), i.e. decode speed. **e2e tok/s**: output tokens ÷ latency.
- **req/s**: successful requests ÷ wall-clock time for the batch (meaningful with concurrency > 1).
- **OK**: response had the expected shape (a tool call, parseable JSON, or non-empty Markdown for image). Content quality is not checked.
- `~` means token counts were estimated (≈4 chars/token) because the API returned no usage data.
