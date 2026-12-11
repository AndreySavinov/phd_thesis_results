# Adaptive Stochastic Collocation Finite Element Methods

This repository contains the MATLAB implementations used to produce the numerical results presented in Chapters 5, 6, and 7 of my PhD thesis. I will add a link to the thesis when it will be published. This is a development of the following project: [Adaptive ML-SCFEM](https://github.com/albespalov/Adaptive_ML-SCFEM)

The code is organised into two archives, corresponding to the numerical methods and experiments considered in the thesis.

## Repository contents

### 1. `convergence_chapter.zip` — Chapter 5

Contains the implementation used to reproduce the numerical results presented in Chapter 5.

- **Main runner:** `singlelevelSC.m`

### 2. `goafem_dim_adaptive.zip` — Chapters 6 and 7

Contains the implementations used to reproduce the numerical results presented in Chapters 6 and 7.

- **Chapter 6:** `goafem_singlelevelSC.m`
- **Chapter 7:** `adaptive_dim_goafem_singlelevelSC.m`

## Requirements

- MATLAB
- Required MATLAB toolboxes and dependencies, if applicable.

## Installation and setup

Before running the numerical experiments, execute the installation script in MATLAB:

```matlab
install_adaptive_scfem
```

## Reproducing the results

After completing the installation and extracting the relevant archive, navigate to the corresponding directory in MATLAB and run the appropriate main script:

| Thesis chapter | Archive | Main script |
|---|---|---|
| Chapter 5 | `convergence_chapter.zip` | `main_runner_singlelevelSC.m` |
| Chapter 6 | `goafem_dim_adaptive.zip` | `goafem_singlelevelSC.m` |
| Chapter 7 | `goafem_dim_adaptive.zip` | `adaptive_dim_goafem_singlelevelSC.m` |

Each script can run the corresponding numerical experiments and generates the results presented in the respective thesis chapter. It is possible to design your experiments in the menu.

