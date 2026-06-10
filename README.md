# Master Thesis — An Embedded Deep Learning Approach for Seed Image Segmentation

**Author:** Camilo Pelaez Garcia  
**Institution:** Universidad Nacional de Colombia  
**Program:** Master in Systems and Computing Engineering  

## Abstract

This thesis presents an embedded deep learning pipeline for automatic seed image segmentation, targeting resource-constrained platforms such as the Raspberry Pi. Three encoder-decoder architectures (FCN, UNet, ResUNet) are evaluated with transfer learning from ImageNet and MobileNetV2 backbones, with a focus on balancing segmentation accuracy and inference efficiency for in-vitro germination monitoring.

## Repository Structure

```
├── Tesis.tex              # Main document entry point
├── Header.tex             # Preamble and package configuration
├── References.bib         # Bibliography
├── Cap1/                  # Introduction
├── Cap2/                  # State of the Art
├── Cap3/                  # Theoretical Framework
├── Cap4/                  # Experiments and Results
├── Cap5/                  # Conclusions
├── Protocol/              # Abstract, resumen, titles, acknowledgements
├── Appendix/              # Appendices
├── Fonts/                 # Ancizar and Noto Sans Mono fonts (UNAL)
└── .github/workflows/     # CI/CD: auto-compile PDF on push
```

## Compiling Locally

Requires **TeX Live 2024+** with XeLaTeX and the following packages:

```bash
# Arch Linux
sudo pacman -S texlive-basic texlive-latexextra texlive-xetex \
               texlive-mathscience texlive-fontsextra \
               texlive-bibtexextra texlive-plaingeneric \
               texlive-latexrecommended texlive-publishers
```

Then compile:

```bash
xelatex Tesis.tex
bibtex Tesis
xelatex Tesis.tex
xelatex Tesis.tex
```

## CI/CD

Every push to `master` or `develop` triggers a GitHub Actions workflow that compiles the PDF and uploads it as a build artifact. Pushes tagged `v*` create a GitHub Release with the PDF attached.

## License

© Camilo Pelaez Garcia — Universidad Nacional de Colombia. All rights reserved.
