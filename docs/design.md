# Design Decisions — a4r0n-tune

## Goals

Specialize models for agent tasks safely and reproducibly.

## Decisions

### PEFT First
**Decision**: Prefer LoRA-family methods over full fine-tuning.  
**Why**: Lower cost, easier distribution, smaller attack surface.

### Data Lineage
**Decision**: Every training run records data hash, filters applied, and config.  
**Why**: Auditability and reproducibility for security research.

### Isolated Training
**Decision**: Training jobs have no internet by default.  
**Why**: Prevents data exfiltration and supply-chain surprises.

### Registry as Source of Truth
**Decision**: Only registry-promoted models are deployable.  
**Why**: Enforces evaluation gates.
