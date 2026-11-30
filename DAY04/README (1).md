# Day 4 — Agentic Bakery Order Assistant

## Overview

Day 4 demonstrates an agent-based assistant for **Sweet Crumbs Home Bakery** using LangChain tools and the Groq API. The assistant can answer bakery questions, calculate prices, check opening hours, collect order details, and save confirmed orders to a Google Sheet.

This notebook builds on the prompt engineering and chatbot concepts covered in Days 1–3.

## Objectives

- Understand the Agentic AI tool-calling pattern
- Define structured inputs with Pydantic models
- Create custom tools for prices, opening hours, and order logging
- Connect a Python notebook to Google Sheets
- Build a conversational bakery order assistant
- Save confirmed customer orders to a spreadsheet

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Groq API
- LangChain
- LangChain Tools
- Pydantic
- Google Sheets API (`gspread`)
- Google Authentication

## Notebook Workflow

```mermaid
flowchart TD
    A[Customer Message] --> B[LangChain Agent]
    B --> C{Select a Tool}
    C --> D[get_price]
    C --> E[is_open]
    C --> F[log_order]
    D --> G[Use Tool Result]
    E --> G
    F --> H[Append Row to Google Sheet]
    G --> B
    H --> B
    B --> I[Friendly Assistant Response]
```

## Assistant Tools

| Tool | Purpose |
|---|---|
| `get_price` | Calculates the total price for a menu item and quantity |
| `is_open` | Checks the bakery's opening hours for a given day |
| `log_order` | Validates and saves a confirmed order to Google Sheets |

## Menu and Opening Hours

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

| Day | Hours |
|---|---|
| Monday–Saturday | 9 am–8 pm |
| Sunday | 10 am–6 pm |

All cakes are available in eggless versions. Orders require at least 24 hours' notice.

## Google Sheets Setup

The notebook creates or accesses a spreadsheet named **Sweet Crumbs Orders** and writes confirmed orders to `Sheet1`.

Each saved order contains:

- Customer name
- Menu item
- Quantity
- Pickup date
- Eggless preference
- Total price

## Prerequisites

- A Google account
- Google Colab access
- A Groq API key
- Google Colab Google Drive access
- Internet access

## How to Run

1. Open [`Day4.ipynb`](./Day4.ipynb) in Google Colab.
2. Install the dependencies:

```bash
pip install -q langchain langchain-groq gspread
```

3. Add a Colab secret named `GROQ_API_KEY`.
4. Run the authentication cells.
5. Approve the Google account access requested by Colab.
6. Run the remaining cells in sequence.
7. Send bakery questions or order requests through the `chat()` function.

Example:

```python
print(chat("Are you open on Sunday? How much are 2 chocolate cakes and 1 plum cake?"))
```

## Security

- Store the Groq API key as a Google Colab secret; do not hard-code or commit it.
- Review Google account permissions before authorizing notebook access.
- Avoid sharing spreadsheets or notebooks that contain customer order details publicly.

## Learning Outcomes

After completing Day 4, you should understand:

- How an agent decides when to call tools
- How Pydantic validates tool inputs
- How tool descriptions guide LLM behavior
- How to maintain agent conversation history
- How to integrate an AI assistant with Google Sheets
- How to build a practical, domain-specific agent workflow

## File

- [`Day4.ipynb`](./Day4.ipynb) — Agentic bakery assistant implementation
