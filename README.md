# Personal Finance Tracker

A conversational AI-powered personal finance assistant built with **Gradio** and the **Groq API**. Track income, log expenses, and get financial insights through natural language chat.

## Features

- Conversational chat interface powered by Groq's LLaMA model
- Income and salary logging per month/year
- Automatic expense categorisation
- Spending summaries and balance checks
- Local SQLite storage
- Gradio web UI

---

## Prerequisites

- Python 3.12 or higher
- A Groq API key (free at [console.groq.com](https://console.groq.com))

---

## Setup

### 1. Clone or navigate to the project

```bash
cd path/to/finance-tracker
```

### 2. Create the virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (Command Prompt)**
```cmd
.venv\Scripts\activate
```

**Windows (PowerShell)**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

You should see `(.venv)` appear in your terminal prompt once activated.

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Copy the example file and fill in your values:

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

Open `.env` and set your Groq API key:

```
GROQ_API_KEY=gsk_your_actual_key_here
MODEL=llama-3.3-70b-versatile
DB_PATH=finance.db
```

**Getting your Groq API key:**
1. Go to [console.groq.com/keys](https://console.groq.com/keys)
2. Sign up for a free account
3. Create a new API key and paste it into `.env`

> Do not wrap the key in quotes. Use `GROQ_API_KEY=gsk_xxx`, not `GROQ_API_KEY="gsk_xxx"`.

---

## Running the App

All conversational AI logic lives inside the Jupyter notebook. Launch it with:

```bash
jupyter notebook
```

Open `notebooks/finance_tracker_old_updated.ipynb` and run all cells. The Gradio interface will launch and print a local URL:

```
Running on: http://127.0.0.1:7860
```

Open that URL in your browser.

---

## Usage

Once the interface is running, type naturally into the chat input.

**Set your monthly salary**
```
My salary for May is Rs. 200,000
```

**Log an expense**
```
I spent Rs. 3,500 on food today
Paid Rs. 1,200 for Uber rides
```

**Check your balance**
```
What is my balance for May?
How much have I spent so far this month?
```

**Get a spending summary**
```
Show me my expense breakdown for March
Where did I spend the most?
```

**Screenshot: Chat interface**
![Chat interface](docs/screenshots/chat_interface.png)

**Screenshot: Expense summary**
![Expense summary](docs/screenshots/expense_summary.png)

---

## Project Structure

```
finance-tracker/
├── main.py                               # Placeholder (app runs from notebook)
├── requirements.txt                      # Python dependencies
├── pyproject.toml                        # Project metadata
├── .env.example                          # Environment variable template
├── .env                                  # Your local config (not committed)
├── .venv/                                # Virtual environment
└── notebooks/
    └── finance_tracker.ipynb             # Main Gradio app
```

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `GROQ_API_KEY` | required | API key from console.groq.com |
| `MODEL` | `llama-3.3-70b-versatile` | Groq model used for responses |
| `DB_PATH` | `finance.db` | Path to the SQLite database file |

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'gradio'`**
The virtual environment is likely not activated or dependencies were not installed.
```bash
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

**`GROQ_API_KEY not found`**
- Confirm `.env` exists in the project root
- Check that `GROQ_API_KEY=gsk_xxx` is set (no quotes around the value)

**`ConnectionError` when running the notebook**
- Check your internet connection
- Verify the Groq API key is valid and not expired
- Restart the Jupyter kernel and re-run all cells

**Database locked error**
- Close any other running instances of the app
- If the issue persists, delete `finance.db` and restart (all stored data will be lost)

---

## Notes

- All amounts are in Sri Lankan Rupees (Rs.)
- Expenses are automatically categorised when no category is specified
- The assistant retains conversation history within a session only
- When no month or year is specified, the current date is used as the default
