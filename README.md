# MLX Models (Apple Silicon)

A small index linking to my **MLX-ready** model collections (docs + links).  
All model artifacts live on **Hugging Face**.

> Benchmarks were measured on **MacBook Pro (M3 Pro)** unless stated otherwise.

---

## Collections

- **SmolLM (tiny + ultra-low RAM)**  
  https://github.com/IrfanUruchi/mlx-models-smol

- **Phi (stronger instruct, larger)**  
  https://github.com/IrfanUruchi/mlx-models-phi

- **Qwen 2.5 (0.5B–1.5B instruct)**  
  https://github.com/IrfanUruchi/mlx-models-qwen

---

## Install

```bash
python3 -m venv mlx-env
source mlx-env/bin/activate
pip install -U mlx-lm
```

## Quick run example

```bash
mlx_lm.generate   --model Irfanuruchi/SmolLM-360M-Instruct-MLX-3bit   --prompt "Reply with exactly 3 bullet points, 4–8 words each: what can you do offline?"   --max-tokens 80
```

---

## Notes

These GitHub repos contain **documentation only** (no weights).  
Licensing and model cards are provided in each Hugging Face repository.
