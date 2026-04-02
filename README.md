# Natural Language Data Profiling Agent

An agentic Jupyter notebook that converts plain English questions into automated data profiling operations using the Claude API. Built to bridge the gap between non-technical users and complex data exploration workflows.

---

## What It Does

Instead of writing pandas code manually, you type a plain English question about your dataset — the agent sends it to Claude, receives the appropriate pandas expression, executes it, and returns the result instantly.

```
User:  "show me null counts in each column"
         ↓
Claude API interprets the question
         ↓
Generated Code:  df.isnull().sum()
         ↓
Result:  product_id      0
         product_name    1
         category        1
         price           1
         units_sold      1
         region          0
```

---

## Features

- Natural language to pandas code generation via LLM (Claude API)
- Automated null detection across all columns
- Column-level statistics — mean, min, max, count
- Data filtering through plain English conditions
- Duplicate row detection
- Schema summary and data type profiling
- Interactive mode — ask unlimited custom questions about any dataset

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data manipulation and profiling |
| Anthropic Claude API | LLM for NL to code generation |
| Jupyter Notebook | Interactive development environment |

---

## Setup

**1. Clone the repository**
```bash
git clone https://github.com/AdityaVenkata/nl-data-profiling-agent.git
cd nl-data-profiling-agent
```

**2. Install dependencies**
```bash
pip install anthropic pandas jupyter
```

**3. Set your API key**

Get your API key from [console.anthropic.com](https://console.anthropic.com)

```bash
export ANTHROPIC_API_KEY="your-api-key-here"
```

Or set it directly in the notebook (do not commit this to GitHub):
```python
client = anthropic.Anthropic(api_key="your-api-key-here")
```

**4. Launch Jupyter and run the notebook**
```bash
jupyter notebook
```
Open `nlp_data_profiling.ipynb` and run all cells top to bottom.

---

## Example Queries

```python
ask_claude("show me null counts in each column")
ask_claude("what is the average price of all products")
ask_claude("show me only products from the West region")
ask_claude("show me a summary of all columns including count mean and min max")
ask_claude("how many duplicate rows are there in the dataset")
```

---

## Project Motivation

This project demonstrates how agentic AI workflows can make data profiling accessible to non-technical users — a key capability in modern data platforms like Salesforce Data Cloud. By combining LLM reasoning with executable pandas operations, it reduces the barrier to data exploration and directly applies concepts from agentic AI and natural language data transformation.

---

## Author

**Venkata Aditya Kantipudi**  
MS Computer Science — NC A&T State University  
[adityakantipudi1111@gmail.com](mailto:adityakantipudi1111@gmail.com)
