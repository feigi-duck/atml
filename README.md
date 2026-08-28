# ATML — Assignment 0: Introduction

**Course:** EE-5102 / CS-6304 — Advanced Topics in Machine Learning
**Assignment:** 0 — Introduction (Pass/Fail, individual)
**Handout date:** 31 July 2026
**Submission deadline:** 20 August 2026
**Report format:** NeurIPS (`report/main.tex`, style in `report/neurips_2023.sty`)

## Deliverables
- A **public GitHub repository** (this one) with a working, reproducible pipeline.
- A full report in **NeurIPS format** (`report/main.tex` → `report/main.pdf`).
- Demonstrated understanding of the model dynamics (allowed to use GPT/Claude for code, but must understand it).
- Link to this repo provided as part of the submission.

## Tasks
| Task | Topic | Folder |
|------|-------|--------|
| 1 | Inner Workings of ResNet-152 (CNNs) | `src/task1_resnet/` |
| 2 | Self-Attention & Vision Transformers (ViT) | `src/task2_vit/` |
| 3 | Contrastive Learning & CLIP | `src/task3_clip/` |
| 4 | Variational Autoencoders (VAE) | `src/task4_vae/` |

## Environment
```bash
pip install -r requirements.txt
```
Some packages (e.g. OpenAI `CLIP`) install from git; see `requirements.txt` notes.

## Repository layout
```
assignment0/
├── README.md
├── requirements.txt
├── PA 0.pdf                 # original assignment handout
├── pa0.txt                  # OCR/extracted text of the handout
├── report/                  # NeurIPS-format report (LaTeX)
│   ├── main.tex
│   └── neurips_2023.sty
├── src/
│   ├── task1_resnet/
│   ├── task2_vit/
│   ├── task3_clip/
│   └── task4_vae/
├── data/                    # datasets (gitignored)
├── figures/                 # generated figures for the report
└── notebooks/               # optional exploratory notebooks
```

## Progress
- [ ] Task 1 — ResNet-152
- [ ] Task 2 — ViT
- [ ] Task 3 — CLIP
- [ ] Task 4 — VAE
- [ ] NeurIPS report
