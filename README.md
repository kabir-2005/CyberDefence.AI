# CyberDefence.AI

Machine learning for network intrusion detection.

## Overview

CyberDefence.AI explores how machine learning can identify suspicious network traffic and support cybersecurity analysis. The intrusion detection model is trained on the NSL-KDD benchmark.

## Workflow

```mermaid
flowchart LR
 A[Network features] --> B[Preprocessing] --> C[ML classifier] --> D[Intrusion prediction]
```

## Quick start

```bash
git clone https://github.com/kabir-2005/CyberDefence.AI.git
cd CyberDefence.AI
pip install -r requirements.txt
python app.py
```

## Evaluation considerations

- Assess precision, recall and F1-score alongside accuracy.
- Examine false positives and detection performance across attack classes.
- Validate on representative modern network traffic before operational use.

## Scope

This is a development project, not a validated production security control. NSL-KDD is a historical benchmark and does not represent every modern threat.

## Author

[Kabir Mishra](https://github.com/kabir-2005)
