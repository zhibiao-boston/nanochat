# nanochat Learning Roadmap

A visual guide to mastering nanochat from scratch to successful reproduction.

---

## 🗺️ The Complete Journey (8 Weeks)

```
Week 1-2: Foundation        [████████████░░░░░░░░░░░░░░░░░░░] 25%
Week 3-4: Training          [████████████░░░░░░░░░░░░░░░░░░░] 25%
Week 5-6: Fine-tuning       [██████████░░░░░░░░░░░░░░░░░░░░░] 20%
Week 7:   Deployment        [██████░░░░░░░░░░░░░░░░░░░░░░░░░] 12%
Week 8:   Mastery           [████████░░░░░░░░░░░░░░░░░░░░░░░░] 18%
```

---

## 📍 Milestones

### 🎯 Milestone 1: Tokenizer (Week 1)
```
Goal: Understand how text becomes tokens

Reading ──> Understanding ──> Implementation
  ↓              ↓                 ↓
tokenizer.py  BPE algorithm   Minimal tokenizer
rustbpe/src   Regex patterns  Custom special tokens
            ══════════════════> CHECKPOINT
```

**Deliverable**: Working tokenizer that can encode/decode text

---

### 🎯 Milestone 2: Model Architecture (Week 2)
```
Goal: Build a transformer from scratch

Reading ──> Understanding ──> Implementation
  ↓              ↓                 ↓
gpt.py       Attention       Tiny transformer
engine.py    KV caching      Generation loop
            ════════════════> CHECKPOINT
```

**Deliverable**: Complete architecture diagram + understanding

---

### 🎯 Milestone 3: First Training (Week 3)
```
Goal: Train a mini-model successfully

Setup ──> Train ──> Evaluate ──> Debug
  ↓         ↓          ↓           ↓
Env        Model      Loss       Fix issues
Config     Training   Metrics    Iterate
          ══════════════════════> CHECKPOINT
```

**Deliverable**: Trained model that generates text (even if nonsense)

---

### 🎯 Milestone 4: Full Pipeline (Week 4-5)
```
Goal: Complete a full training run

Tokenizer ──> Pretrain ──> Finetune ──> Chat
    ↓           ↓            ↓          ↓
  BPE         Base         SFT       Deploy
           ════════════════════════> CHECKPOINT
```

**Deliverable**: Working chat model you can talk to

---

### 🎯 Milestone 5: Optimization (Week 6)
```
Goal: Understand and optimize performance

Speed   Memory   Quality   Monitoring
  ↓        ↓        ↓           ↓
Profile Optimize  Debug     Logging
     ═══════════════════> CHECKPOINT
```

**Deliverable**: Optimized training and fast inference

---

### 🎯 Milestone 6: Mastery (Week 7-8)
```
Goal: Complete reproduction + custom features

Reproduction ──> Custom ──> Innovation ──> Mastery
      ↓           ↓            ↓            ↓
  Full Run    Modifications  New Ideas   Expertise
            ══════════════════════════════> CHECKPOINT
```

**Deliverable**: Custom project showcasing your mastery

---

## 🔄 The Training Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│                    DATA PREPARATION                     │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              1. TOKENIZER TRAINING                       │
│  • Download text data                                    │
│  • Train BPE tokenizer on ~2B chars                     │
│  • Save tokenizer and token bytes                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              2. PRETRAINING (BASE MODEL)                 │
│  • Train transformer on tokenized text                  │
│  • 20:1 data:param ratio (Chinchilla)                   │
│  • Evaluate on validation loss                          │
│  • Save checkpoint                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              3. MIDTRAINING (CONVERSATION)               │
│  • Teach model conversation format                      │
│  • Introduce special tokens                             │
│  • Synthetic identity data                              │
│  • Save checkpoint                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│       4. SUPERVISED FINE-TUNING (CHAT SFT)              │
│  • Domain adaptation to chat                             │
│  • Improve response quality                             │
│  • Save checkpoint                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│      5. REINFORCEMENT LEARNING (OPTIONAL)               │
│  • RLHF for better responses                            │
│  • Reward modeling                                       │
│  • Save checkpoint                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                6. EVALUATION                            │
│  • ARC, GSM8K, MMLU, HumanEval                          │
│  • Generate report                                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  7. DEPLOYMENT                          │
│  • CLI chat interface                                   │
│  • Web UI                                               │
│  • Chat with your model!                                │
└─────────────────────────────────────────────────────────┘
```

---

## 🎓 Learning Progression

### Beginner (Weeks 1-2)
**You can**:
- [ ] Read and understand Python code
- [ ] Explain what a tokenizer does
- [ ] Draw a basic transformer block

**Focus**: Understanding concepts

---

### Intermediate (Weeks 3-4)
**You can**:
- [ ] Modify model architecture
- [ ] Train on custom data
- [ ] Debug training issues
- [ ] Interpret loss curves

**Focus**: Hands-on training

---

### Advanced (Weeks 5-6)
**You can**:
- [ ] Implement custom layers
- [ ] Optimize training speed
- [ ] Fine-tune effectively
- [ ] Deploy models

**Focus**: Production-ready systems

---

### Expert (Weeks 7-8)
**You can**:
- [ ] Reproduce from scratch
- [ ] Add novel features
- [ ] Optimize for specific domains
- [ ] Mentor others

**Focus**: Innovation and mastery

---

## 🎯 Skill Matrix

### Core Skills
```
┌────────────────────────────────────────────┐
│ Skill              │ Novice │ Master │ Date │
├────────────────────┼────────┼────────┼──────┤
│ Tokenization       │   ☐    │   ☐    │      │
│ Model Architecture │   ☐    │   ☐    │      │
│ Training Loop      │   ☐    │   ☐    │      │
│ Fine-tuning        │   ☐    │   ☐    │      │
│ Inference          │   ☐    │   ☐    │      │
│ Deployment         │   ☐    │   ☐    │      │
└────────────────────────────────────────────┘
```

### Practical Skills
```
┌────────────────────────────────────────────┐
│ Skill              │ Novice │ Master │ Date │
├────────────────────┼────────┼────────┼──────┤
│ Debugging          │   ☐    │   ☐    │      │
│ Optimization       │   ☐    │   ☐    │      │
│ Custom Evaluation  │   ☐    │   ☐    │      │
│ Documentation      │   ☐    │   ☐    │      │
└────────────────────────────────────────────┘
```

---

## 📚 Weekly Schedule

### Week 1: Setup & Tokenization
- **Monday**: Set up environment, read codebase
- **Tuesday**: Study tokenizer implementation
- **Wednesday**: Understand BPE algorithm
- **Thursday**: Implement minimal tokenizer
- **Friday**: Review and checkpoint

### Week 2: Architecture
- **Monday**: Study GPT architecture
- **Tuesday**: Understand attention mechanism
- **Wednesday**: Study RoPE and QK norm
- **Thursday**: Trace forward pass
- **Friday**: Draw architecture diagram

### Week 3: Pretraining
- **Monday**: Read training code
- **Tuesday**: Understand optimizers
- **Wednesday**: Set up data pipeline
- **Thursday**: Run first training
- **Friday**: Debug and iterate

### Week 4: Advanced Training
- **Monday**: Study fine-tuning
- **Tuesday**: Implement custom training
- **Wednesday**: Optimization techniques
- **Thursday**: Evaluation setup
- **Friday**: Mid-checkpoint

### Week 5: Fine-tuning
- **Monday**: Study SFT implementation
- **Tuesday**: Understand conversation format
- **Wednesday**: Run midtraining
- **Thursday**: Run SFT
- **Friday**: Evaluate results

### Week 6: Deployment
- **Monday**: Study inference engine
- **Tuesday**: Understand KV caching
- **Wednesday**: Deploy web interface
- **Thursday**: Test and debug
- **Friday**: Chat with model!

### Week 7: Mastery
- **Monday**: Full pipeline walkthrough
- **Tuesday**: Customization
- **Wednesday**: Optimization
- **Thursday**: Advanced features
- **Friday**: Prepare for final project

### Week 8: Final Project
- **Monday-Wednesday**: Build custom project
- **Thursday**: Test and document
- **Friday**: Present and celebrate!

---

## 🎖️ Achievement Badges

Earn these as you progress:

- 🏅 **Tokenizer Guru**: Completed all tokenization tasks
- 🏅 **Architect**: Drew complete architecture diagram
- 🏅 **Trainer**: Successfully trained a model
- 🏅 **Evaluator**: Implemented custom evaluation
- 🏅 **Deployer**: Deployed working chat interface
- 🏅 **Master**: Completed full reproduction
- 🏅 **Innovator**: Created custom project
- 🏅 **Mentor**: Helped others learn

---

## 💡 Pro Tips

1. **Start Small**: Always begin with minimal examples
2. **Read First**: Understand before modifying
3. **Use Print**: Debugging with print statements
4. **Version Control**: Git is your friend
5. **Take Notes**: Document what you learn
6. **Ask Questions**: Check discussions regularly
7. **Practice**: Implement variations
8. **Share**: Help others and get feedback

---

## 📊 Time Investment

- **Minimum**: 10 hours/week (total: 80 hours)
- **Recommended**: 15 hours/week (total: 120 hours)
- **Deep Dive**: 20 hours/week (total: 160 hours)

**Remember**: Quality > Speed. Understanding > Copying.

---

## 🌟 Success Criteria

You've mastered nanochat when you can:

1. ✅ Explain every component in your own words
2. ✅ Train a model from scratch
3. ✅ Modify architecture confidently
4. ✅ Debug training issues independently
5. ✅ Deploy your model
6. ✅ Help others learn

**Good luck on your learning journey! 🚀**
