# NanoGPT Pro

NanoGPT Pro is a multi-architecture NanoGPT research suite, released as a
compiled wheel. Install the binary release wheel to run checkpoints, and use
`lm-evaluation-harness/` in this repository, the bundled evaluation harness
with the NanoGPT Pro bridge, to evaluate them.

## Requirements

- Linux x86_64 for the release wheel
- Python 3.14
- `uv`
- A CUDA-capable PyTorch environment for GPU inference
- A NanoGPT Pro checkpoint saved in Hugging Face format for inference or
  evaluation

Checkpoints and evaluation outputs are intentionally not committed. Put large
outputs on local scratch storage when available.

## Architectures

NanoGPT Pro is organized around **Fast Weight Attention (FWA)**, a unifying
framework that casts recurrent state writes as online learning rules. DeltaNet,
Mamba, Lightning Attention, and the project's Falcon family are concrete
implementations of this framework, provided alongside standard
softmax-attention baselines:

- **Softmax attention:** MHA + RoPE, MHA + ALiBi, MHA + GRAPE, GQA, MQA, MLA,
  TPA, and related attention variants.
- **FWA · DeltaNet:** DeltaNet and Gated DeltaNet, with chunked Triton and FLA
  kernels and context-dependent `beta`/`lambda`/`eta` gating.
- **FWA · Linear / SSM:** Mamba 2, Mamba 3, and Lightning Attention.
- **FWA · Falcon:** Falcon-1/2/3 and Falcon-1A/2A/3A variants.

## Install

Download the release wheel and install it into a Python 3.14 environment:

```bash
git clone https://github.com/nanogptpro/nanogptpro.git
cd nanogptpro

curl -LO https://github.com/nanogptpro/nanogptpro/releases/download/v1.0.0/nanogptpro-1.0.0-cp314-cp314-linux_x86_64.whl

uv venv --python 3.14 .venv
source .venv/bin/activate
uv pip install ./nanogptpro-1.0.0-cp314-cp314-linux_x86_64.whl
```

Check that the runtime is available:

```bash
python -c "import nanogptpro; print(nanogptpro.__version__)"
python -c "from nanogptpro.model_registry import list_model_ids; print('\n'.join(list_model_ids()[:20]))"
nanogptpro-generate --help
```

Run the commands from a work directory outside the repository root if you add
local Python files, so nothing shadows the installed package on `sys.path`.

## Inference

Run generation from a local checkpoint directory:

```bash
nanogptpro-generate \
  --model-id gpt-mha-rope \
  --checkpoint /path/to/checkpoint \
  --prompt "The theorem states that" \
  --max-new-tokens 128 \
  --device cuda \
  --dtype bfloat16
```

For a CPU smoke test, use a short generation and float32:

```bash
nanogptpro-generate \
  --model-id gpt-mha-rope \
  --checkpoint /path/to/checkpoint \
  --prompt "Hello" \
  --max-new-tokens 16 \
  --device cpu \
  --dtype float32
```

The default `--tokenizer auto` reads tokenizer hints from checkpoint
`config.json` when available. If the checkpoint config does not identify the
tokenizer, pass it explicitly:

```bash
# GPT-2/tiktoken style tokenizer
nanogptpro-generate \
  --model-id gpt-mha-rope \
  --checkpoint /path/to/checkpoint \
  --prompt "Hello" \
  --tokenizer gpt2 \
  --encoding gpt2

# Hugging Face tokenizer directory or model id
nanogptpro-generate \
  --model-id gpt-mha-rope \
  --checkpoint /path/to/checkpoint \
  --prompt "Hello" \
  --tokenizer hf \
  --hf-tokenizer-id /path/to/tokenizer \
  --local-files-only
```

You can also call the Python API directly:

```python
import torch

from nanogptpro.llm import LLM
from nanogptpro.sampling_params import SamplingParams
from nanogptpro.tokenizer import TokenizerConfig

llm = LLM.from_checkpoint(
    model_id="gpt-mha-rope",
    checkpoint="/path/to/checkpoint",
    tokenizer=TokenizerConfig(tokenizer="auto"),
    device=torch.device("cuda"),
    dtype=torch.bfloat16,
)

print(llm.generate_one("The theorem states that", SamplingParams(max_new_tokens=128)))
```

## Evaluate a Checkpoint

Install the bundled evaluation harness in the same environment you use for
inference:

```bash
source .venv/bin/activate
uv pip install -e "./lm-evaluation-harness[hf]"
```

Run the convenience wrapper with a local checkpoint directory:

```bash
bash lm-evaluation-harness/test.sh \
  /path/to/checkpoint \
  auto \
  0 \
  results/checkpoint \
  arc_easy,hellaswag
```

The checkpoint directory should contain a Hugging Face style `config.json` and
model weights. If `config.json` includes `nanogptpro_model_type`, leave the
second argument as `auto`. If that field is missing, pass the model id as the
second argument:

```bash
bash lm-evaluation-harness/test.sh \
  /path/to/checkpoint \
  gpt-mha-linear_attention_wd_ctxlambda \
  0 \
  results/checkpoint \
  arc_easy,hellaswag
```

If tokenizer information is not stored in the checkpoint config, pass the
tokenizer path or Hugging Face tokenizer id as the sixth argument:

```bash
bash lm-evaluation-harness/test.sh \
  /path/to/checkpoint \
  auto \
  0 \
  results/checkpoint \
  arc_easy,hellaswag \
  gpt2
```

## Checkpoint Notes

- Prefer checkpoints whose `config.json` contains `architectures` and
  `nanogptpro_model_type`.
- Pass an explicit `--model-id` when running inference on older checkpoints
  without `nanogptpro_model_type`.
- Some LM Evaluation Harness tasks download datasets on first use.

## Citation

If you use NanoGPT Pro in research, please cite:

```bibtex
@misc{nanogptpro2026,
  title   = {NanoGPT Pro: A Multi-Architecture NanoGPT Research Suite},
  author  = {Yifan Zhang and {NanoGPT Pro Contributors}},
  journal = {nanogptpro.github.io},
  month   = {May},
  year    = {2026},
  url     = {https://github.com/nanogptpro/nanogptpro}
}
```
