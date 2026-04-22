# Explainable Customer Retention Pipeline

A churn-risk system that produces a **reasoning trace alongside every prediction**, not just a score. Layered symbolic, Bayesian, and LLM reasoning so a human operator can audit *why* a customer got flagged before acting on the recommendation.

## TL;DR

Given a customer's historical interactions, billing data, and resolution patterns, the pipeline outputs:

1. A churn-risk category (low / medium / high)
2. A structured list of **signals** detected (failed resolutions, high fees, regional risk flags, etc.)
3. A personalised retention action (loyalty offer, discount, service intervention)
4. A natural-language **rationale** the operator can inspect before approving the action

Built around the principle that customer-retention decisions cost money and touch real people, so the system is designed for sign-off, not autonomy.

## Why this problem

Most churn models output a single probability. Useful to a statistician, useless to the customer-success rep who has to pick up the phone and actually *do* something. Two specific gaps:

- **No evidence trail.** If a model says "90% churn risk", the rep can't tell a senior manager why without running separate analytics.
- **Opaque failure modes.** When a model flags the wrong customer, there's no way to trace which signal drove the bad call.

This pipeline attacks both. Each prediction carries its reasoning with it.

## Architecture

```mermaid
flowchart LR
    A[Customer JSON<br/>historical + new] --> B[Behavioural analysis<br/>fees, resolutions, region]
    B --> C[Symbolic signal extraction]
    B --> D[Bayesian risk estimation]
    C --> E[LLM reasoning layer<br/>Gemini or OpenAI]
    D --> E
    E --> F[Output<br/>risk + signals + action + rationale]
```

Each layer produces evidence a reviewer can audit independently:

- **Symbolic signals** are rule-based and deterministic. Same input, same signal set.
- **Bayesian layer** gives calibrated probabilities with clear priors.
- **LLM layer** synthesises the above into a recommendation with natural-language justification.

No single black box. Every output is reconstructible from the layers beneath it.

## How it works

1. Load historical and new customer data from JSON.
2. Flatten into scenario-level records per customer.
3. Extract behavioural patterns: failed resolutions, high fees, regional risk flags.
4. Classify each scenario into a category via LLM, grounded in historical trends.
5. Detect churn-related signals and assess risk.
6. Generate a personalised retention action with the reasoning that led to it.
7. Write predictions (with rationale) to `output/new_customers_predictions.json`.

## Tech

Python - PyTorch-compatible - Gemini / OpenAI APIs - Jupyter / VSCode - Bayesian reasoning - LLM-based generative reasoning

## Repo tour

```
.
├── data/
│   ├── historical_customers.json   # past customer trajectories
│   └── new_customers.json          # test set awaiting prediction
├── output/
│   └── new_customers_predictions.json
├── main.ipynb                      # end-to-end pipeline
├── requirements.txt
└── README.md
```

## Run it

1. Create a Python or conda env and activate.
2. `pip install -r requirements.txt`
3. Create `.env` with at least one of:
   ```
   GOOGLE_API_KEY=your_gemini_api_key
   OPENAI_API_KEY=your_openai_api_key
   ```
4. Place `historical_customers.json` and `new_customers.json` under `data/`.
5. Open `main.ipynb` and run all cells.
6. Inspect predictions at `output/new_customers_predictions.json`.

## Where this could go

- Measure rationale faithfulness: swap the LLM's stated signals with synthetic counterfactuals and check whether the recommendation changes accordingly.
- Add a small held-out labelled set and report calibration (ECE, Brier score) alongside accuracy.
- Compare against a single-call LLM baseline to quantify what the layered architecture actually buys.
- Extend to adjacent domains with similar "prediction + justification" needs: loan default, insurance claims triage, clinical triage.

## Contact

mohanselvan.r.5814@gmail.com
