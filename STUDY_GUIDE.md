# nanochat Study Guide: Learning Path from Zero to Reproduction

This guide is designed for learners to reproduce nanochat—a full-stack implementation of an LLM like ChatGPT. The study plan is divided into progressive challenges with small, manageable tasks.

## 🎯 Learning Objectives

By the end of this study path, you will understand and reproduce:
- Building a BPE tokenizer from scratch
- Training a transformer-based language model
- Fine-tuning for conversational capabilities
- Reinforcement learning for improved responses
- Deploying a ChatGPT-like interface

---

## 📚 Phase 1: Understanding the Foundation (Week 1-2)

### Challenge 1.1: Tokenization Deep Dive
**Goal**: Understand how text becomes tokens

**Tasks**:
- [ ] **Task 1.1.1**: Read `nanochat/tokenizer.py` and understand the two tokenizer implementations (HuggingFace and RustBPE)
- [ ] **Task 1.1.2**: Study the `SPLIT_PATTERN` regex and explain what each part does
- [ ] **Task 1.1.3**: Read `rustbpe/src/lib.rs` to understand the Rust BPE implementation
- [ ] **Task 1.1.4**: Write a simple Python script that manually applies the split pattern to sample text
- [ ] **Task 1.1.5**: Understand why `byte_fallback=True` is needed in the BPE trainer
- [ ] **Task 1.1.6**: Trace through the tokenizer's `encode()` and `decode()` functions

**Learning Checkpoint**: Implement a minimal tokenizer that can:
- Tokenize a simple sentence
- Decode tokens back to text
- Handle special tokens like `<|bos|>`

---

### Challenge 1.2: Transformer Architecture Fundamentals
**Goal**: Understand the GPT architecture used in nanochat

**Tasks**:
- [ ] **Task 1.2.1**: Read `nanochat/gpt.py` thoroughly
- [ ] **Task 1.2.2**: Explain what RMSNorm does (line 36-38) and why there are no learnable params
- [ ] **Task 1.2.3**: Understand Rotary Positional Embeddings (RoPE) - lines 41-49
- [ ] **Task 1.2.4**: Study the attention mechanism with QK norm (lines 51-100+)
- [ ] **Task 1.2.5**: Understand Group Query Attention (GQA) and why `n_kv_head` can differ from `n_head`
- [ ] **Task 1.2.6**: Trace through a single forward pass with example dimensions

**Learning Checkpoint**: Draw the architecture diagram showing:
- Token embeddings
- Rotary embeddings
- Self-attention mechanism
- MLP blocks
- Output projection

---

### Challenge 1.3: Data Flow & Batching
**Goal**: Understand how data flows through the system

**Tasks**:
- [ ] **Task 1.3.1**: Read `nanochat/dataloader.py`
- [ ] **Task 1.3.2**: Understand how `tokenizing_distributed_data_loader` works
- [ ] **Task 1.3.3**: Trace how data is sharded and distributed across GPUs
- [ ] **Task 1.3.4**: Read `nanochat/dataset.py` to understand data preparation
- [ ] **Task 1.3.5**: Understand the concept of batch size vs device batch size

**Learning Checkpoint**: Modify the data loader to add data augmentation and verify it works

---

## 🔧 Phase 2: Training Mechanics (Week 3-4)

### Challenge 2.1: Pretraining (Base Model)
**Goal**: Train a language model from scratch

**Tasks**:
- [ ] **Task 2.1.1**: Read `scripts/base_train.py` completely
- [ ] **Task 2.1.2**: Understand the training loop structure (lines 182-315)
- [ ] **Task 2.1.3**: Explain gradient accumulation (lines 96-102)
- [ ] **Task 2.1.4**: Study the optimizer setup (lines 140-141) - why Muon vs AdamW?
- [ ] **Task 2.1.5**: Understand the learning rate scheduler (lines 153-167)
- [ ] **Task 2.1.6**: Understand the Chinchilla scaling law (lines 125-136)
- [ ] **Task 2.1.7**: Implement a minimal training script that trains on toy data

**Learning Checkpoint**: Run `scripts/base_train.py` on a small model (depth=4) to completion on CPU or your available hardware

---

### Challenge 2.2: Understanding Optimizers
**Goal**: Understand Muon and AdamW optimizers

**Tasks**:
- [ ] **Task 2.2.1**: Read `nanochat/adamw.py` to understand AdamW
- [ ] **Task 2.2.2**: Read `nanochat/muon.py` to understand Muon optimizer
- [ ] **Task 2.2.3**: Explain why different learning rates are used for embeddings vs matrices
- [ ] **Task 2.2.4**: Understand momentum scheduling (lines 170-173 in base_train.py)
- [ ] **Task 2.2.5**: Study gradient clipping (lines 275-277)

**Learning Checkpoint**: Write a simple MLP optimizer that switches between AdamW and Muon dynamically

---

### Challenge 2.3: Evaluation Metrics
**Goal**: Understand how models are evaluated

**Tasks**:
- [ ] **Task 2.3.1**: Read `nanochat/loss_eval.py` to understand bits-per-byte (BPB)
- [ ] **Task 2.3.2**: Read `scripts/base_eval.py` to understand CORE metric
- [ ] **Task 2.3.3**: Read each task file in `tasks/` directory:
  - `tasks/arc.py` - AI2 Reasoning Challenge
  - `tasks/gsm8k.py` - Grade School Math
  - `tasks/humaneval.py` - Code generation
  - `tasks/mmlu.py` - Massive Multitask Understanding
- [ ] **Task 2.3.4**: Understand how the evaluation loop works
- [ ] **Task 2.3.5**: Implement a custom evaluation task

**Learning Checkpoint**: Add a new evaluation metric to the evaluation pipeline

---

## 🎨 Phase 3: Fine-Tuning & Chat (Week 5-6)

### Challenge 3.1: Midtraining & Special Tokens
**Goal**: Teach the model to use conversation format

**Tasks**:
- [ ] **Task 3.1.1**: Read `scripts/mid_train.py`
- [ ] **Task 3.1.2**: Understand the conversation format and special tokens (lines 13-25 in tokenizer.py)
- [ ] **Task 3.1.3**: Study `render_conversation()` (lines 258-342 in tokenizer.py)
- [ ] **Task 3.1.4**: Understand the mask mechanism for training only assistant responses
- [ ] **Task 3.1.5**: Trace how synthetic identity conversations are incorporated

**Learning Checkpoint**: Create your own synthetic conversation dataset and train on it

---

### Challenge 3.2: Supervised Fine-Tuning (SFT)
**Goal**: Improve model's conversational abilities

**Tasks**:
- [ ] **Task 3.2.1**: Read `scripts/chat_sft.py`
- [ ] **Task 3.2.2**: Understand how SFT differs from pretraining
- [ ] **Task 3.2.3**: Study the data format for chat fine-tuning
- [ ] **Task 3.2.4**: Understand why different hyperparameters are used for SFT

**Learning Checkpoint**: Fine-tune your model on a custom conversation dataset

---

### Challenge 3.3: RL (Optional but Advanced)
**Goal**: Understand reinforcement learning for LLMs

**Tasks**:
- [ ] **Task 3.3.1**: Read `scripts/chat_rl.py`
- [ ] **Task 3.3.2**: Understand the reward mechanism
- [ ] **Task 3.3.3**: Study how RL improves on specific tasks (especially GSM8K)
- [ ] **Task 3.3.4**: Implement a simple reward function

**Learning Checkpoint**: Run RL training for a few steps and observe reward improvements

---

## 🚀 Phase 4: Inference & Deployment (Week 7)

### Challenge 4.1: Inference Engine
**Goal**: Understand efficient generation with KV caching

**Tasks**:
- [ ] **Task 4.1.1**: Read `nanochat/engine.py` thoroughly
- [ ] **Task 4.1.2**: Understand KV cache (lines 56-124)
- [ ] **Task 4.1.3**: Study `generate()` function (lines 164-291)
- [ ] **Task 4.1.4**: Understand how tool use (calculator) is integrated
- [ ] **Task 4.1.5**: Explain why prefix caching is used for batch generation
- [ ] **Task 4.1.6**: Study the sampling mechanism (lines 129-144)

**Learning Checkpoint**: Implement a simple generation loop without KV cache, then optimize it

---

### Challenge 4.2: Web Interface
**Goal**: Deploy the model with a UI

**Tasks**:
- [ ] **Task 4.2.1**: Read `scripts/chat_web.py`
- [ ] **Task 4.2.2**: Read `nanochat/ui.html`
- [ ] **Task 4.2.3**: Understand FastAPI integration
- [ ] **Task 4.2.4**: Study how streaming responses work
- [ ] **Task 4.2.5**: Customize the UI with your own styling

**Learning Checkpoint**: Deploy your model on a web interface and chat with it

---

## 🧩 Phase 5: The Complete Pipeline (Week 8)

### Challenge 5.1: Understanding speedrun.sh
**Goal**: Understand the entire training pipeline

**Tasks**:
- [ ] **Task 5.1.1**: Read `speedrun.sh` line by line
- [ ] **Task 5.1.2**: Document what each section does
- [ ] **Task 5.1.3**: Understand the data download strategy (lines 62-92)
- [ ] **Task 5.1.4**: Calculate token requirements for a model
- [ ] **Task 5.1.5**: Understand checkpoint management
- [ ] **Task 5.1.6**: Study the report generation (lines 135-137)

**Learning Checkpoint**: Create your own training pipeline script with custom stages

---

### Challenge 5.2: Reproduction Challenge
**Goal**: Train a model from scratch end-to-end

**Tasks**:
- [ ] **Task 5.2.1**: Set up environment and dependencies
- [ ] **Task 5.2.2**: Download and prepare training data
- [ ] **Task 5.2.3**: Train tokenizer
- [ ] **Task 5.2.4**: Pretrain base model
- [ ] **Task 5.2.5**: Run midtraining
- [ ] **Task 5.2.6**: Fine-tune with SFT
- [ ] **Task 5.2.7**: Evaluate on all benchmarks
- [ ] **Task 5.2.8**: Deploy and chat with your model!

**Learning Checkpoint**: Successfully complete a full training run and generate a report

---

## 🎓 Advanced Challenges (Optional)

### Challenge A.1: Custom Architecture
- Implement a different attention mechanism (e.g., FlashAttention)
- Try different activation functions
- Experiment with layer count and dimensions

### Challenge A.2: Custom Data
- Create your own training dataset
- Implement data filtering and cleaning
- Experiment with data augmentation

### Challenge A.3: Optimization
- Implement gradient checkpointing
- Optimize memory usage
- Improve training speed

### Challenge A.4: Monitoring
- Add custom logging and metrics
- Implement early stopping
- Create visualization dashboards

---

## 📝 Study Resources

### Required Reading (Order Matters!)
1. `README.md` - Overview
2. `nanochat/tokenizer.py` - Tokenization
3. `nanochat/gpt.py` - Model architecture
4. `nanochat/dataloader.py` - Data handling
5. `scripts/base_train.py` - Training
6. `nanochat/engine.py` - Inference
7. `speedrun.sh` - Complete pipeline

### Practice Exercises
- Week 1: Implement a toy BPE tokenizer
- Week 2: Build a tiny transformer from scratch
- Week 3: Train on a small dataset
- Week 4: Implement custom evaluation
- Week 5: Fine-tune for a specific task
- Week 6: Build a chat interface
- Week 7: Optimize inference speed
- Week 8: Full reproduction

### Debugging Tips
1. Always check tensor shapes and dtypes
2. Start with tiny models (depth=4, seq_len=512)
3. Use CPU for initial debugging
4. Log everything extensively
5. Compare with reference implementations

---

## 🎯 Success Metrics

You've successfully mastered nanochat when you can:
- [ ] Train a small model from scratch in < 1 hour
- [ ] Explain every component in your own words
- [ ] Modify the architecture confidently
- [ ] Add new training stages
- [ ] Debug training issues effectively
- [ ] Deploy your model successfully

---

## 🤝 Getting Help

### If you're stuck:
1. Read the code comments thoroughly
2. Check existing GitHub issues/discussions
3. Use print debugging extensively
4. Start with smaller scale experiments
5. Ask specific questions with code snippets

### Common Pitfalls:
- **OOM (Out of Memory)**: Reduce batch size or model size
- **Slow training**: Check if using GPU properly, reduce evaluation frequency
- **Poor results**: Ensure enough data, check hyperparameters
- **Tokenizer issues**: Verify data preprocessing

---

## 🏁 Final Project

Create a **"mini-nanochat"** that:
- Uses a different model architecture (e.g., LLaMA-style)
- Trains on a custom domain (e.g., medical, legal, code)
- Implements custom training techniques
- Achieves good performance on specialized benchmarks

**Good luck with your learning journey! 🚀**
