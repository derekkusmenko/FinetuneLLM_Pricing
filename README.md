# Semantic Insurance Pricing with Large Language Models

Companion notebooks for *Semantic insurance pricing with large language models* (Christopher Blier-Wong and Derek Kusmenko).

The repository provides three self-contained notebooks covering the main modeling workflows from the paper on the French motor third-party liability dataset (`freMTPL2freq`, OpenML ID 41214). Each notebook uses the paper defaults and loads the released checkpoints out of the box, and can be switched to retrain from scratch or run a small quick demo.

## Notebooks

1. **`01_pipeline_embedding_glm_shap.ipynb`**: Two-stage pipeline (`Qwen3-Embedding-0.6B` -> `StandardScaler` -> `PCA` -> Poisson GLM with log exposure offset) and tabular SHAP interpretation in the nine original rating variables. Loads `models/two_stage_n500000_k48.npz` by default so you can score the test split and run SHAP without re-embedding all 500,000 training policies.
2. **`02_finetune_lora_cosent.ipynb`**: Contrastive fine-tuning of `Qwen3-Embedding-0.6B` with LoRA on the attention projections using CoSENT + Matryoshka loss, followed by downstream PCA + Poisson GLM evaluation (embeddings alone and raw covariates + embeddings). Loads `adapters/textbook-qwen3-0p6b-freqsim-100kpair-1ep` by default.
3. **`03_end_to_end_poisson.ipynb`**: End-to-end fine-tuning of `Qwen3-Embedding-0.6B` with LoRA and a LayerNorm + MLP pricing head trained directly under the Poisson negative log-likelihood with fixed log exposure offset. Loads `adapters/qwen3-0p6b-lora-poisson-e2e-controlled-textbook` (`adapter_model.safetensors` and `pricing_head.pt`) by default.

## Expected Directory Layout

Place the released split file and checkpoints alongside the notebooks:

```text
.
├── 01_pipeline_embedding_glm_shap.ipynb
├── 02_finetune_lora_cosent.ipynb
├── 03_end_to_end_poisson.ipynb
├── freMTPL2freqClean_split.csv
├── models/
│   └── two_stage_n500000_k48.npz
└── adapters/
    ├── textbook-qwen3-0p6b-freqsim-100kpair-1ep/
    └── qwen3-0p6b-lora-poisson-e2e-controlled-textbook/
```

## Quick Demo vs. Paper Reproduction

- **Evaluate released checkpoints (default):** Run any notebook as-is with the files above in place.
- **Retrain from scratch:** Set `LOAD_PRETRAINED_GLM = False` (Notebook 01), `FORCE_RETRAIN = True` (Notebook 02), or `LOAD_PRETRAINED = False` (Notebook 03).
- **Fast local test:** Set `QUICK_DEMO = True` in the Parameters cell of any notebook to run on a small subset.

## Reference Test Results (67,801 test policies, split `T`)

| Model | Notebook | Test Mean Poisson Deviance |
| :--- | :--- | :---: |
| Frozen Qwen + PCA (K = 48) + Poisson GLM | `01` | `0.248063` |
| Contrastive LoRA + PCA (K = 192) + Poisson GLM | `02` | `0.237287` |
| Raw covariates + Contrastive LoRA (K = 192) + Poisson GLM | `02` | `0.236983` |
| End-to-end Qwen + LoRA + MLP Poisson head | `03` | `0.235644` |
