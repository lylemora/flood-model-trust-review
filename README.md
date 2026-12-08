# Flood Model Trust Review

A DS 4002 case study for 2nd-year students. Based on a Project 3 by Lyle Mora and Bhargav Garre Venkata.

## The mission
After a hurricane, drones photograph thousands of flooded properties. A deep learning model labels every pixel and turns the labels into a flood score. As the analyst at a county emergency operations center, you decide whether the incident commander should trust it, and you write a one-page recommendation.

## What you will do
Explore the class balance, read the model's results, and write a one-page PDF recommendation. You do not need to train a model.

## What is in this repo
| Item | What it is |
|---|---|
| `Hook_Document.pdf` | One-page mission briefing. Start here. |
| `Rubric.pdf` | The task and the criteria for success. |
| `data/` | Per-class results and notes on the full dataset. |
| `Scripts/` | A starter notebook, plus optional notebooks for exploring the full dataset and training the model (`Scripts/optional/`). |
| `Supplemental_Materials/` | Reading list and the two sources to start with. |

## Getting started
1. Read the hook, then the rubric.
2. Open `Scripts/starter_notebook.ipynb` in Jupyter or Colab.
3. Skim the reading list if any term is new.

## Where this comes from
This case study is based on our DS 4002 Project 3, "Flood Impact Scoring from Post-Hurricane Aerial Imagery" (Group LB), which trained a U-Net on FloodNet and missed its accuracy goal for flooded buildings and roads. The full project repo is at https://github.com/bgv2/DS4002-LB.

## Credits and license
Data: FloodNet Supervised v1.0 (Rahnemoonfar et al., 2021), licensed CDLA-Permissive 1.0 and not redistributed here. Course: DS 4002, instructor Loreto Alonzi.
