# nanochat Learning Checklist

Use this checklist to track your progress through the nanochat study guide. Mark tasks as you complete them.

---

## Phase 1: Foundation (Weeks 1-2)

### 🔹 Tokenization
- [ ] Task 1.1.1: Read and understand tokenizer.py (both implementations)
- [ ] Task 1.1.2: Explained the SPLIT_PATTERN regex components
- [ ] Task 1.1.3: Read rustbpe/src/lib.rs completely
- [ ] Task 1.1.4: Wrote a script applying split pattern manually
- [ ] Task 1.1.5: Understood byte_fallback requirement
- [ ] Task 1.1.6: Traced encode()/decode() functions
- [ ] ✅ **Checkpoint**: Built a working minimal tokenizer

### 🔹 Architecture
- [ ] Task 1.2.1: Read and understood gpt.py architecture
- [ ] Task 1.2.2: Explained RMSNorm implementation
- [ ] Task 1.2.3: Understood Rotary Embeddings (RoPE)
- [ ] Task 1.2.4: Explained attention mechanism with QK norm
- [ ] Task 1.2.5: Understood Group Query Attention (GQA)
- [ ] Task 1.2.6: Traced a forward pass with example dimensions
- [ ] ✅ **Checkpoint**: Drew complete architecture diagram

### 🔹 Data Flow
- [ ] Task 1.3.1: Read dataloader.py
- [ ] Task 1.3.2: Understood tokenizing_distributed_data_loader
- [ ] Task 1.3.3: Traced data sharding across GPUs
- [ ] Task 1.3.4: Read and understood dataset.py
- [ ] Task 1.3.5: Understood batch vs device batch size
- [ ] ✅ **Checkpoint**: Modified data loader with augmentation

---

## Phase 2: Training (Weeks 3-4)

### 🔹 Pretraining
- [ ] Task 2.1.1: Read base_train.py completely
- [ ] Task 2.1.2: Understood training loop structure
- [ ] Task 2.1.3: Explained gradient accumulation
- [ ] Task 2.1.4: Understood Muon vs AdamW optimizers
- [ ] Task 2.1.5: Understood learning rate scheduler
- [ ] Task 2.1.6: Understood Chinchilla scaling law
- [ ] Task 2.1.7: Implemented minimal training script
- [ ] ✅ **Checkpoint**: Completed a small model training run

### 🔹 Optimizers
- [ ] Task 2.2.1: Read and understood adamw.py
- [ ] Task 2.2.2: Read and understood muon.py
- [ ] Task 2.2.3: Explained embedding vs matrix learning rates
- [ ] Task 2.2.4: Understood momentum scheduling
- [ ] Task 2.2.5: Understood gradient clipping
- [ ] ✅ **Checkpoint**: Implemented dual-optimizer system

### 🔹 Evaluation
- [ ] Task 2.3.1: Read loss_eval.py (bits-per-byte)
- [ ] Task 2.3.2: Read base_eval.py (CORE metric)
- [ ] Task 2.3.3: Read all task files (arc, gsm8k, humaneval, mmlu)
- [ ] Task 2.3.4: Understood evaluation loop
- [ ] Task 2.3.5: Implemented custom evaluation
- [ ] ✅ **Checkpoint**: Added new evaluation metric

---

## Phase 3: Fine-Tuning & Chat (Weeks 5-6)

### 🔹 Midtraining
- [ ] Task 3.1.1: Read mid_train.py
- [ ] Task 3.1.2: Understood conversation format & special tokens
- [ ] Task 3.1.3: Studied render_conversation()
- [ ] Task 3.1.4: Understood mask mechanism
- [ ] Task 3.1.5: Traced identity conversations integration
- [ ] ✅ **Checkpoint**: Created custom conversation dataset

### 🔹 SFT
- [ ] Task 3.2.1: Read chat_sft.py
- [ ] Task 3.2.2: Understood SFT vs pretraining difference
- [ ] Task 3.2.3: Studied chat fine-tuning data format
- [ ] Task 3.2.4: Understood SFT hyperparameters
- [ ] ✅ **Checkpoint**: Fine-tuned on custom conversations

### 🔹 RL (Advanced)
- [ ] Task 3.3.1: Read chat_rl.py
- [ ] Task 3.3.2: Understood reward mechanism
- [ ] Task 3.3.3: Studied RL improvements on GSM8K
- [ ] Task 3.3.4: Implemented custom reward function
- [ ] ✅ **Checkpoint**: Ran RL training successfully

---

## Phase 4: Inference & Deployment (Week 7)

### 🔹 Inference Engine
- [ ] Task 4.1.1: Read engine.py thoroughly
- [ ] Task 4.1.2: Understood KV cache mechanics
- [ ] Task 4.1.3: Studied generate() function
- [ ] Task 4.1.4: Understood tool use integration
- [ ] Task 4.1.5: Explained prefix caching for batches
- [ ] Task 4.1.6: Studied sampling mechanism
- [ ] ✅ **Checkpoint**: Implemented optimized generation

### 🔹 Web Interface
- [ ] Task 4.2.1: Read chat_web.py
- [ ] Task 4.2.2: Read ui.html
- [ ] Task 4.2.3: Understood FastAPI integration
- [ ] Task 4.2.4: Studied streaming responses
- [ ] Task 4.2.5: Customized UI styling
- [ ] ✅ **Checkpoint**: Deployed working chat interface

---

## Phase 5: Complete Pipeline (Week 8)

### 🔹 Understanding Pipeline
- [ ] Task 5.1.1: Read speedrun.sh line-by-line
- [ ] Task 5.1.2: Documented each section
- [ ] Task 5.1.3: Understood data download strategy
- [ ] Task 5.1.4: Calculated token requirements
- [ ] Task 5.1.5: Understood checkpoint management
- [ ] Task 5.1.6: Studied report generation
- [ ] ✅ **Checkpoint**: Created custom training pipeline

### 🔹 Full Reproduction
- [ ] Task 5.2.1: Set up environment & dependencies
- [ ] Task 5.2.2: Downloaded & prepared data
- [ ] Task 5.2.3: Trained tokenizer
- [ ] Task 5.2.4: Pretrained base model
- [ ] Task 5.2.5: Ran midtraining
- [ ] Task 5.2.6: Fine-tuned with SFT
- [ ] Task 5.2.7: Evaluated all benchmarks
- [ ] Task 5.2.8: Deployed and chatted!
- [ ] ✅ **Checkpoint**: Completed full training run

---

## Advanced Challenges (Optional)

### Custom Architecture
- [ ] Implemented FlashAttention
- [ ] Tried different activations
- [ ] Experimented with architecture variants

### Custom Data
- [ ] Created own training dataset
- [ ] Implemented data filtering
- [ ] Added data augmentation

### Optimization
- [ ] Implemented gradient checkpointing
- [ ] Optimized memory usage
- [ ] Improved training speed

### Monitoring
- [ ] Added custom logging
- [ ] Implemented early stopping
- [ ] Created visualization dashboards

---

## Final Project Checklist

### Project: mini-nanochat
- [ ] Chose different model architecture
- [ ] Created custom domain dataset
- [ ] Implemented custom training techniques
- [ ] Achieved good performance on benchmarks
- [ ] Wrote project documentation
- [ ] Presented/demonstrated the project

---

## Weekly Progress Tracker

**Week 1 Progress**: ___ / 16 tasks
- Foundation: ___ / 11 tasks
- Architecture: ___ / 7 tasks

**Week 2 Progress**: ___ / 16 tasks
- Data: ___ / 5 tasks
- Started Training: ___ / 11 tasks

**Week 3 Progress**: ___ / 16 tasks
- Pretraining: ___ / 7 tasks
- Optimizers: ___ / 5 tasks
- Evaluation: ___ / 5 tasks

**Week 4 Progress**: ___ / 11 tasks
- SFT: ___ / 4 tasks
- RL: ___ / 4 tasks

**Week 5 Progress**: ___ / 11 tasks
- Inference: ___ / 6 tasks
- Deployment: ___ / 5 tasks

**Week 6 Progress**: ___ / 14 tasks
- Pipeline: ___ / 6 tasks
- Reproduction: ___ / 8 tasks

**Week 7 Progress**: ___ / 10 tasks
- Advanced: ___ / 10 tasks

**Week 8 Progress**: ___ / 6 tasks
- Final Project: ___ / 6 tasks

---

## Notes Section

Use this space to track insights, bugs found, or questions:

### Week 1 Notes:
```

```

### Week 2 Notes:
```

```

### Week 3 Notes:
```

```

### Week 4 Notes:
```

```

### Week 5 Notes:
```

```

### Week 6 Notes:
```

```

### Week 7 Notes:
```

```

### Week 8 Notes:
```

```
