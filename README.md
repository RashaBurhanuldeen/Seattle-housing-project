# Seattle Housing Project

Can an AI analyst give reliable insights from a small dataset, and know where the evidence stops?

## What I did

- Analyzed a Seattle housing dataset in Python (Pandas, NumPy, Matplotlib) in Google Colab
- Built an AI Analyst Agent to generate insights from the data
- Built a separate Critic Agent to check those insights, flag unsupported assumptions, and separate correlation from causation
- Tested whether the AI would name its limits, like sample size and missing variables, instead of generalizing

## Tools

Python, Jupyter Notebook, Google Colab, AI-assisted analysis

## Setup

Install libraries with `pip install -r requirements.txt`. The AI agent cells need your own OpenAI key set as the `OPENAI_API_KEY` environment variable. Never paste a key into the notebook.

## Files

- `Seattle_housing_project_final_notebook.ipynb` is the full analysis
- `washington_ultimate.csv` is the dataset

## What I learned

Traditional analysis establishes the evidence. AI can help translate it, but only with a check on what the data can actually support.
