# Architecture — a4r0n-tune

## Pipeline

```mermaid
graph TD
    A[Raw Data] --> B[PII Filter & Sanitizer]
    B --> C[Format & Tokenize]
    C --> D[Training Orchestrator]
    E[Base Model] --> D
    D --> F[Adapter Output]
    F --> G[Evaluation Gate]
    G --> H[Model Registry]
    H --> I[Deployment Artifact]
```

## Components

- **Data Prep**: Cleaning, formatting (instruction, chat, tool-use), privacy filters
- **Training Orchestrator**: Manages distributed or single-node jobs, checkpointing
- **Adapter Generator**: LoRA/QLoRA weights + config
- **Model Registry**: Metadata, hashes, evaluation scores, lineage
- **Eval Gate**: Automatic quality and safety checks before promotion

## Security Boundaries

Training jobs run in isolated environments with no outbound network by default.
