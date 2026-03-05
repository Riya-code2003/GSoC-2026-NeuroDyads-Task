# GSoC 2026: NeuroDyads Pre-Task Evaluation

This repository contains the technical task for the **ML4SCI: NeuroDyads** project.

## Project Overview
The goal of this task was to analyze dyadic EEG data (Speaker-Listener) to identify neural patterns associated with Positive and Negative affect.

## Technical Implementation
* **Preprocessing:** Applied 1.0 Hz - 45.0 Hz bandpass filtering to mitigate low-frequency drift.
* **Feature Engineering:** Synchronized and concatenated dual-participant data into a **128-channel** input matrix.
* **Modeling:** Utilized **CEBRA** (Self-Supervised Learning) to project high-dimensional EEG signals into a 3D latent space.

## Key Result
The model successfully extracted a latent structure where Positive and Negative social interactions form distinct clusters, demonstrating the feasibility of using CEBRA for hyperscanning analysis.


