# Simple LLM Calling with LangChain

A beginner-friendly Jupyter notebook that shows how to call Large Language Models (LLMs) using LangChain, with Google Gemini and Groq.

## What You Will Learn

- Loading API keys from a `.env` file
- Calling an LLM with a single prompt
- Using system and human messages
- Controlling the output with `temperature`
- Calling Groq-hosted models with `ChatGroq`

## Project Structure

```
llm-calling/
├── 1_simple_llm_calling/
│   └── call_llm.ipynb
├── requirements.txt
└── README.md
```

## Setup

1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/simple-llm-calling-langchain.git
cd simple-llm-calling-langchain
```

2. Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

3. Install the dependencies

```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the project folder and add your API keys

```
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

You can get the keys from [Google AI Studio](https://aistudio.google.com) and [Groq Console](https://console.groq.com).

## Usage

Open `1_simple_llm_calling/call_llm.ipynb` in Jupyter or VS Code and run the cells from top to bottom.

## Example

```python
from dotenv import load_dotenv
from langchain_google_genai import ChatGoogleGenerativeAI

load_dotenv()

llm = ChatGoogleGenerativeAI(model="gemini-3.5-flash-lite")
response = llm.invoke("How many moons does Jupiter have?")
print(response.text)
```

## Tech Stack

- Python
- LangChain
- Google Gemini
- Groq
- Jupyter Notebook

## Note

Never upload your `.env` file to GitHub. It is listed in `.gitignore`.