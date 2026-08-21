# Hyperbolic GNN for Protein-Ligand Binding Inference

> Research showcase — code available under NDA/academic collaboration.

## Overview

This project develops a **Hyperbolic Graph Neural Network with Mixture of Experts (MoE)** for protein-ligand binding inference. The architecture leverages non-Euclidean geometry to model the hierarchical organization of protein structure, enabling more expressive representations than Euclidean approaches.

## Architecture

- **Hyperbolic Transformer Encoder** — maps protein structure into hyperbolic space (Poincaré ball model) where hierarchical relationships embed naturally
- **Mixture of Experts Routing** — specialized expert networks handle diverse binding regimes (hydrophobic, hydrogen bonding, electrostatic, etc.)
- **Topological Data Analysis** — persistence barcodes provide structural features and verification signals
- **Agentic Workflow Layer** — governed inference pipeline with provenance tracking and structural guardrails

## Current Status

The model is showing **early signs of meaningful binding inference** — predicting protein-ligand interactions beyond random baseline. Training is scaling up with focus on:

- Reproducible evaluation metrics
- Cross-dataset generalization
- Production-ready inference pipelines

## Publications

*In preparation — preprint coming soon.*

## Connect

- [LinkedIn](https://www.linkedin.com/in/ray-swan-b973525/)
- [Portfolio](http://rayswan.ai)

