# customer retention agent with multi-step reasoning

## Overview

This project builds an agentic pipeline to analyze customer interaction scenarios, predict churn risk, and recommend retention actions for company in telecom industry. The workflow demonstrates how structured LLM reasoning can complement data-driven churn analysis, producing explainable and adaptive retention strategies that evolve with customer patterns.

## Process

Customer data from historical and new JSON files is loaded, flattened into scenario-level records, and analyzed to uncover behavioral patterns such as failed resolutions, high fees, and regional risks. Each customer scenario is then classified into a category using an LLM, compared against historical trends to detect churn-related signals, and assessed for churn risk. Finally, the system recommends a personalized retention action such as a discount, loyalty offer, or service intervention based on the identified signals, churn level, and customer history.

## Project Structure
```
.
├── data/
│   ├── historical_customers.json
│   └── new_customers.json
├── output/
│   └── new_customers_predictions.json
├── main.ipynb          # Main notebook
├── requirements.txt    # Dependencies
└── README.md 
```

## Usage

1. Create a new python or conda environment and activate it.
1. Run the command to install all dependencies, `pip install -r requirements.txt`
1. Create a `.env` file with one or more of the following:
    ```
    GOOGLE_API_KEY=your_gemini_api_key
    OPENAI_API_KEY=your_openai_api_key
    ```
1. Place the data files `historical_customers.json` and `new_customers.json` in the data directory as shown in the project structure.

1. Open `main.ipynb` in a software of your choice (Jupyter / VSCode / PyCharm) and execute all the cell sequentially.

1. Final predictions (potential retention actions) are saved in:
`./output/new_customers_predictions.json`

## Support
For any questions or issues, please write to mohanselvan.r.5814@gmail.com