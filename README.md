# lllama — CPU LLM Inference Engine (Llama2) in LisaacΩ

**lllama** runs Llama2 Transformer models (`stories15M.bin` / `llama2.c` format) on CPU at **301.8 tokens/sec** using **LisaacΩ** with AVX2 + FMA vectorization and `-hyper_boost -march=native -ffast-math`.

---

## Visual Performance Comparison (`stories15M.bin`, 200 tokens on CPU)

```text
Throughput (Tokens/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
lllama (LisaacΩ AVX2+FMA)   ████████████████████████████████████  301.8 tok/s (662.6 ms)  [5.2x vs Rust!]
Rust 1.99 (-O3 native)      ███████                                58.2 tok/s (3,434 ms)
```

| Engine | Model | Time (200 tokens) | Throughput |
| :--- | :---: | :---: | :---: |
| **Rust 1.99 (`-O3 -C target-cpu=native`)** | `stories15M.bin` | 3,434.0 ms | 58.2 tokens/sec |
| **`lllama` (LisaacΩ AVX2+FMA)** | **`stories15M.bin`** | **662.6 ms** | **301.8 tokens/sec (5.2x)** |

---

## Build & Run

From `Lisaac/`:

```powershell
# 1. Download tokenizer and stories15M weights
curl -L -o projects/lllama/tokenizer.bin "https://github.com/karpathy/llama2.c/raw/master/tokenizer.bin"
curl -L -o projects/lllama/stories15M.bin "https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin"

# 2. Compile with -hyper_boost (-O3) + AVX2/FMA
.\bin\lisaac.exe projects\lllama\lllama.li -hyper_boost -cc_option "-march=native -ffast-math" -q

# 3. Generate 200 tokens
.\projects\lllama\lllama.exe projects\lllama\stories15M.bin projects\lllama\tokenizer.bin 200
```
