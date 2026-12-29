# LSAF-RRSIS

## Loopback Semantic Activation Framework for Referring Remote Sensing Image Segmentation

LSAF approaches referring remote sensing image segmentation as a closed-loop semantic reasoning process rather than conventional one-shot grounding. It decomposes a referring expression, grounds target semantics in visual content, and uses semantic consistency to guide iterative mask refinement.

## Core Contributions

- **Soft Semantic Decomposition:** Adaptively organizes referring expressions into Target, Reference, and Relation semantic slots.
- **Concept-Level Visual Grounding:** Aligns target semantics with the SAM3 prompt space while preserving contextual semantic evidence.
- **Loopback Semantic Feedback:** Evaluates consistency between predicted masks and referring expressions to support iterative refinement.

## Method Overview

LSAF first decomposes the expression into semantic slots. Target semantics guide visual grounding, with reference and relation information retained as context. The predicted mask is then checked against the expression, and semantic feedback supports refinement.

## Framework Illustration

*Placeholder: framework illustration will be added.*

## Qualitative Results

*Placeholder: qualitative comparisons will be added.*

## Quantitative Results

*Placeholder: quantitative results will be added.*

## Installation

*Placeholder: installation instructions will be provided with the code release.*

## Dataset Preparation

*Placeholder: dataset preparation instructions will be provided with the code release.*

## Training and Inference

*Placeholder: training and inference instructions will be provided with the code release.*

## Code Availability

The implementation is currently being prepared for release. Source code, experimental configurations, and related documentation will be made available following the peer-review process.
