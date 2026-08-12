# CivicLens

CivicLens is an AI-assisted civic issue assessment prototype that analyzes images of public spaces, identifies possible civic issues, collects structured verification evidence, estimates severity, and generates an incident report.

## What it does

CivicLens currently supports seven issue categories:

- Pothole or road damage
- Garbage accumulation
- Blocked drain
- Broken streetlight
- Water leakage
- Unsafe obstruction
- No obvious civic issue

The system follows a simple workflow:

**Image → AI classification → evidence → human verification → severity → recommended action → incident report**

## Why CivicLens

Image classification alone is not always enough to determine how serious a civic issue is. For example, identifying a pothole does not automatically tell us whether it is shallow, deep, dangerous, or in the path of vehicles.

CivicLens therefore separates the initial AI prediction from the final assessment. The reviewer can provide structured evidence before a severity level and recommended action are generated.

## Features

- Seven-category civic issue classification
- Model score and top predictions
- Visual evidence handling
- Issue-specific assessment questions
- Human verification
- Evidence-based severity assessment
- Priority and recommended action
- Structured civic incident report
- Interactive Gradio prototype

## Severity levels

### Low
Minor issue with limited immediate impact.

### Medium
Noticeable issue that may affect normal use or create moderate risk.

### High
Serious issue with significant safety, accessibility, environmental, or infrastructure impact.

When there is insufficient evidence, CivicLens can return:

**Requires verification**

rather than assigning an unsupported severity.

## Evaluation

A small manually curated test set was used for an initial baseline evaluation.

- Valid test cases: 3
- Correct predictions: 2
- Incorrect predictions: 1
- Baseline accuracy: 66.67%

One additional test image was considered ambiguous and was excluded from the accuracy calculation.

The evaluation also showed that visually similar civic conditions can be confused by the classifier. This is one reason CivicLens includes a human verification stage.

This baseline should not be interpreted as real-world accuracy because the evaluation dataset is small.

## Example

For a pothole case, a reviewer can provide:

- Size: medium
- In vehicle path: yes
- Depth: moderate
- Appears dangerous: no

CivicLens can then produce:

**Severity:** Medium

**Recommended action:** Route for timely civic inspection

## Technology

- Python
- PyTorch
- Hugging Face Transformers
- SigLIP
- Gradio
- Google Colab

## Project structure

```text
CivicLens/
├── CivicLens_Hackathon_Final.ipynb
└── README.md
