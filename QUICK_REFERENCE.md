# nanochat Quick Reference Guide

Quick commands and debugging tips for common tasks in nanochat.

---

## 📋 Table of Contents
1. [Environment Setup](#environment-setup)
2. [Common Commands](#common-commands)
3. [Training Scenarios](#training-scenarios)
4. [Debugging](#debugging)
5. [File Locations](#file-locations)
6. [Troubleshooting](#troubleshooting)

---

## 🔧 Environment Setup

### Initial Setup
```bash
# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment
uv venv

# Activate virtual environment
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate     # Windows

# Install dependencies
uv sync --extra gpu

# Build Rust tokenizer
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
uv run maturin develop --release --manifest-path rustbpe/Cargo.toml
```

### Check GPU availability
```bash
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}'); print(f'Device: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else \"CPU\"}')"
```

---

## 🚀 Common Commands

### Training

#### Download data
```bash
# Download 8 shards (~800MB)
python -m nanochat.dataset -n 8

# Download all 1822 shards (~180GB)
python -m nanochat.dataset -n 1822
```

#### Train tokenizer
```bash
# Train on 2B characters
python -m scripts.tok_train --max_chars=2000000000

# Evaluate tokenizer
python -m scripts.tok_eval
```

#### Pretrain base model
```bash
# Single GPU
python -m scripts.base_train

# 8 GPUs
torchrun --standalone --nproc_per_node=8 -m scripts.base_train

# Custom depth
torchrun --standalone --nproc_per_node=8 -m scripts.base_train -- --depth=12

# Small model for testing
python -m scripts.base_train --depth=4 --max_seq_len=512 --device_batch_size=1 --eval_tokens=512 --core_metric_every=-1 --total_batch_size=512 --num_iterations=20
```

#### Run midtraining
```bash
torchrun --standalone --nproc_per_node=8 -m scripts.mid_train
```

#### Run SFT
```bash
torchrun --standalone --nproc_per_node=8 -m scripts.chat_sft
```

#### Run RL (optional)
```bash
torchrun --standalone --nproc_per_node=8 -m scripts.chat_rl
```

### Evaluation

#### Evaluate base model
```bash
torchrun --standalone --nproc_per_node=8 -m scripts.base_eval
```

#### Evaluate chat model
```bash
torchrun --standalone --nproc_per_node=8 -m scripts.chat_eval -- -i sft
```

### Inference

#### CLI chat
```bash
python -m scripts.chat_cli -p "Why is the sky blue?"

# Interactive mode (no -p flag)
python -m scripts.chat_cli
```

#### Web UI
```bash
python -m scripts.chat_web
# Then visit http://localhost:8000
```

### Report
```bash
# Reset report
python -m nanochat.report reset

# Generate report
python -m nanochat.report generate

# View report
cat report.md
```

---

## 📊 Training Scenarios

### Quick Test Run (CPU/Mac)
```bash
bash dev/runcpu.sh
```

### Speedrun (4 hours on 8xH100)
```bash
bash speedrun.sh

# Or with screen
screen -L -Logfile speedrun.log -S speedrun bash speedrun.sh

# Watch progress
tail -f speedrun.log
```

### Mini Training (for debugging)
```bash
python -m scripts.base_train \
  --depth=4 \
  --max_seq_len=512 \
  --device_batch_size=1 \
  --num_iterations=100 \
  --eval_every=50
```

### Custom Model Size
```bash
# d26 model (GPT-2 grade)
python -m nanochat.dataset -n 450
torchrun --standalone --nproc_per_node=8 -m scripts.base_train --depth=26 --device_batch_size=16
```

---

## 🐛 Debugging

### Check Tensor Shapes
Add this to your code:
```python
def debug_shapes(**kwargs):
    for name, tensor in kwargs.items():
        print(f"{name}: {tensor.shape}")

# Usage
debug_shapes(x=x, y=y, logits=logits)
```

### Memory Issues

#### Check VRAM usage
```bash
nvidia-smi
watch -n 1 nvidia-smi  # Continuous monitoring
```

#### Reduce batch size
```bash
python -m scripts.base_train --device_batch_size=16  # Default is 32
# Or try 8, 4, 2, or even 1 for very small GPUs
```

#### Enable gradient checkpointing
```python
# In your training script
model = torch.compile(model, mode="reduce-overhead")
```

### Checkpoint Issues

#### List checkpoints
```bash
ls ~/.cache/nanochat/base_checkpoints/
```

#### Load specific checkpoint
```python
from nanochat.checkpoint_manager import load_model
model, tokenizer, meta = load_model("base", device, phase="eval")
# meta contains checkpoint info
```

### Data Issues

#### Inspect tokenized data
```python
from nanochat.dataloader import tokenizing_distributed_data_loader

loader = tokenizing_distributed_data_loader(
    batch_size=1, 
    seq_len=512, 
    split="train"
)
x, y = next(loader)
print(f"Batch shape: {x.shape}, {y.shape}")
print(f"Sample token: {x[0, :20]}")
```

#### Check tokenizer
```python
from nanochat.tokenizer import get_tokenizer

tokenizer = get_tokenizer()
# Encode
tokens = tokenizer.encode("Hello, world!", prepend="<|bos|>")
print(f"Tokens: {tokens}")
# Decode
text = tokenizer.decode(tokens)
print(f"Text: {text}")
```

### Common Errors

#### OOM (Out of Memory)
```bash
# Reduce batch size
--device_batch_size=16

# Reduce sequence length
--max_seq_len=1024

# Use smaller model
--depth=10
```

#### CUDA errors
```bash
# Clear CUDA cache
python -c "import torch; torch.cuda.empty_cache()"

# Restart
pkill python
```

#### Import errors
```bash
# Reinstall
rm -rf .venv
uv venv
uv sync --extra gpu
source .venv/bin/activate
```

---

## 📂 File Locations

### Cache Directory
```bash
~/.cache/nanochat/
```

### Important Files
```
~/.cache/nanochat/
├── tokenizer/               # Trained tokenizer
├── tokenized_data/          # Tokenized training data
├── base_checkpoints/d20/    # Base model checkpoints
├── mid_checkpoints/d20/     # Midtraining checkpoints
├── sft_checkpoints/d20/     # SFT checkpoints
├── rl_checkpoints/d20/      # RL checkpoints
└── eval_bundle/             # Evaluation data
```

### Project Files
```
nanochat/
├── tokenizer.py            # Tokenizer implementation
├── gpt.py                  # Model architecture
├── engine.py               # Inference engine
├── dataloader.py           # Data loading
└── ...

scripts/
├── base_train.py           # Pretraining
├── mid_train.py            # Midtraining
├── chat_sft.py             # SFT
└── ...

tasks/
├── arc.py                  # ARC evaluation
├── gsm8k.py                # GSM8K evaluation
└── ...
```

---

## 🛠️ Troubleshooting

### Problem: Training stuck
**Solution**:
```bash
# Check if GPU is being used
nvidia-smi

# Check logs for errors
tail -f speedrun.log

# Try single GPU to debug
python -m scripts.base_train --device_batch_size=1
```

### Problem: Poor performance
**Solutions**:
1. Train longer: increase `num_iterations`
2. Use more data: increase number of shards
3. Adjust learning rates
4. Check data quality

### Problem: CUDA out of memory
**Solutions**:
1. Reduce `device_batch_size` (try 16, 8, 4, 2, 1)
2. Reduce `max_seq_len` (try 1024, 512)
3. Use smaller model: reduce `depth`
4. Enable gradient checkpointing

### Problem: Import errors
**Solutions**:
```bash
# Rebuild
rm -rf .venv
uv venv
uv sync --extra gpu
source .venv/bin/activate

# Rebuild tokenizer
uv run maturin develop --release --manifest-path rustbpe/Cargo.toml
```

### Problem: Wrong tensor shapes
**Debug**:
```python
# Add shape debugging
import torch

def debug(x, name="tensor"):
    print(f"{name}: shape={x.shape}, dtype={x.dtype}, device={x.device}")

debug(input_tensor, "input")
```

### Problem: Slow training
**Solutions**:
1. Use GPU: `device_type=cuda`
2. Increase batch size (if memory allows)
3. Use compiled model: `torch.compile(model)`
4. Use mixed precision: already enabled by default
5. Check GPU utilization: `nvidia-smi`

---

## 📝 Useful Code Snippets

### Load a trained model
```python
from nanochat.common import compute_init
from nanochat.checkpoint_manager import load_model

ddp, ddp_rank, ddp_local_rank, ddp_world_size, device = compute_init()
model, tokenizer, meta = load_model("base", device, phase="eval")
print(f"Loaded checkpoint: {meta}")
```

### Generate text
```python
from nanochat.engine import Engine

engine = Engine(model, tokenizer)
prompt = "The capital of France is"
tokens = tokenizer.encode(prompt, prepend="<|bos|>")

for token_column, _ in engine.generate(tokens, max_tokens=32, temperature=0.8):
    token = token_column[0]
    char = tokenizer.decode([token])
    print(char, end="", flush=True)
```

### Evaluate on custom task
```python
from nanochat.engine import Engine

model.eval()
engine = Engine(model, tokenizer)

# Your custom evaluation
results = []
for test_case in test_cases:
    tokens = tokenizer.encode(test_case.prompt)
    output, _ = engine.generate_batch(tokens, max_tokens=100)
    result = tokenizer.decode(output[0])
    results.append(evaluate(result, test_case.expected))
```

### Custom training
```python
import torch
from nanochat.gpt import GPT, GPTConfig

# Create model
config = GPTConfig(sequence_len=1024, vocab_size=65536, n_layer=12)
model = GPT(config).to(device)

# Train one batch
x, y = get_batch()  # shape: (B, T)
with torch.amp.autocast(device_type="cuda", dtype=torch.bfloat16):
    loss = model(x, y)
loss.backward()
optimizer.step()
```

---

## 🎯 Performance Benchmarks

Expected results for a trained d20 model:
- **Tokens/sec**: ~50K-100K (depending on hardware)
- **MFU**: ~40-50% (on H100)
- **Training time**: ~4 hours (8xH100)
- **Parameters**: ~561M
- **CORE metric**: ~0.22

---

## 📚 Additional Resources

### Documentation
- Read the original README: `README.md`
- Check GitHub discussions for Q&A
- Study the code comments (very helpful!)

### Tools
```bash
# Profile Python code
python -m cProfile -o profile.txt scripts/base_train.py

# Monitor memory
ps aux | grep python

# Check disk usage
du -sh ~/.cache/nanochat/
```

### Tips
1. Always start with tiny models when debugging
2. Use CPU for initial testing if GPU isn't available
3. Read error messages carefully - they're usually helpful
4. Check tensor shapes at each step
5. Log everything during development
6. Use git to track changes

---

**Last updated**: Check repository for latest commands and best practices.
