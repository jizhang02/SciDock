# Notes

## Technical notes

- [202410] [C/C++ setup](./docs/Install-C%2B%2B.md) — Compiler setup and basic development tools.
- [202410] [Command cheat sheet](./docs/cheatsheet.markdown) — Frequently used commands for quick reference.
- [202410] [CuPy](./docs/CuPy.md) — GPU-backed arrays and installation notes.
- [202410] [Deep learning workflow](./docs/DL-workflow.md) — Data preparation, training, testing, and evaluation.
- [202410] [Medical imaging software](./docs/Medical-imaging-processing-software.md) — Notes on Fiji, 3D Slicer, ITK-SNAP, and ParaView.
- [202410] [nnU-Net setup](./docs/Install-nnUnet.md) — Installation and workflow notes.
- [202410] [OpenGATE on WSL](./docs/Install-OpenGATE-on-WSL.md) — Setup notes for simulation work.
- [202410] [Python arguments](./docs/PassArguementsPython.md) — Passing arguments from the command line.
- [202410] [ROOT on WSL](./docs/Install-ROOT-on-WSL.md) — Installation notes for the ROOT data analysis framework.
- [202410] [Singularity on WSL](./docs/Install-Singularity-on-WSL.md) — Container setup and execution examples.
- [202410] [SLURM](./docs/SLURM.md) — Cluster job submission examples.
- [202410] [TensorFlow and CUDA on WSL](./docs/Install-Tensorflow-on-WSL.md) — GPU environment setup.
- [202410] [VS Code](./docs/Play-with-vscode.md) — Editor and development workflow notes.
- [202501] [Code formatting](./docs/CodeFormatting.md) — A reference for formatting source code.
- [202507] [Git in VS Code](./docs/Git-VSCode.md) — A guide to common Git operations in the editor.
- [202605] [Clean Code notes (Chinese)](./docs/Clean-code-note-cn.md) — Notes on names, functions, error handling, and related practices.
- [202610] [LLM prompts](./docs/llm-prompt.md) — Prompt examples for research and repository analysis.

## Technical reports

This repo collects my unperfect technical reports during my study, where these reports contains good and bad experiment results.

- [201903] [U-Net](./Tech-Reports/reports/Technical_Report_201903_UNet.pdf) — U-Net segmentation experiments.
- [201904] [Segmentation and loss functions](./Tech-Reports/reports/Technical_Report_201904_SegmentationLoss.pdf) — Loss functions for image segmentation.
- [201909] [Multiclass segmentation](./Tech-Reports/reports/Technical_Report_201909_MulticlassSegmentation.pdf) — Experiments on segmentation with multiple classes.
- [201910] [Kappa loss](./Tech-Reports/reports/Technical_Report_201910_Kappaloss.pdf) — Kappa-based training for segmentation.
- [201912] [V-Net](./Tech-Reports/reports/Technical_Report_201912_VNet.pdf) — Experiments with volumetric segmentation.
- [202001] [Deep Bayesian models](./Tech-Reports/reports/Technical_Report_202001_DeepBayesian.pdf) — Notes on Bayesian deep learning.
- [202001] [Regression CNN](./Tech-Reports/reports/Technical_Report_202001_RegressionCNN.pdf) — Experiments with a convolutional regression model.
- [202008] [Explainable AI](./Tech-Reports/reports/Technical_Report_202008_XAI.pdf) — Model explanation experiments.
- [202104] [ACDC dataset](./Tech-Reports/reports/Technical_Report_202104_ACDC.pdf) — Work with the cardiac MRI dataset.
- [202110] [Head circumference and cardiac volume prediction](./Tech-Reports/reports/Technical_Report_202110_HCACDC.pdf) — Experiments on two imaging measurements.
- [202111] [Vision Transformer](./Tech-Reports/reports/Technical_Report_202111_ViT.pdf) — Experiments with ViT.

## File tree

```text
notes/
├── docs/
│   ├── fig/
│   │   ├── history-OS.png
│   │   ├── install-singularity.png
│   │   ├── medai.png
│   │   ├── net.png
│   │   ├── nnU-Net_overview.png
│   │   ├── use-singularity.png
│   │   └── vscode.png
│   ├── cheatsheet.markdown
│   ├── Clean-code-note-cn.md
│   ├── CodeFormatting.md
│   ├── CuPy.md
│   ├── DL-workflow.md
│   ├── Git-VSCode.md
│   ├── Install-C++.md
│   ├── Install-nnUnet.md
│   ├── Install-OpenGATE-on-WSL.md
│   ├── Install-ROOT-on-WSL.md
│   ├── Install-Singularity-on-WSL.md
│   ├── Install-Tensorflow-on-WSL.md
│   ├── llm-prompt.md
│   ├── Medical-imaging-processing-software.md
│   ├── PassArguementsPython.md
│   ├── Play-with-vscode.md
│   ├── SLURM.md
│   ├── vscode.png
│   └── wordcloud.csv
├── Tech-Reports/
│   └── reports/
│       ├── Technical_Report_201903_UNet.pdf
│       ├── Technical_Report_201904_SegmentationLoss.pdf
│       ├── Technical_Report_201909_MulticlassSegmentation.pdf
│       ├── Technical_Report_201910_Kappaloss.pdf
│       ├── Technical_Report_201912_VNet.pdf
│       ├── Technical_Report_202001_DeepBayesian.pdf
│       ├── Technical_Report_202001_RegressionCNN.pdf
│       ├── Technical_Report_202008_XAI.pdf
│       ├── Technical_Report_202104_ACDC.pdf
│       ├── Technical_Report_202110_HCACDC.pdf
│       └── Technical_Report_202111_ViT.pdf
└── README.md
```
