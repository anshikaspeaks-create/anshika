# anshika
ai-study-assistant/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
import openai

openai.api_key = "YOUR_API_KEY"

def summarize_text(text):
    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "You are a helpful study assistant."},
            {"role": "user", "content": f"Summarize and simplify this text:\n{text}"}
        ]
    )
    return response["choices"][0]["message"]["content"]

user_input = input("Enter your study text: ")
result = summarize_text(user_input)

print("\n--- AI Summary ---\n")
print(result)

openai

# AI Study Assistant

A simple AI-powered tool that summarizes and simplifies study material.

## Features
- Text summarization
- Easy explanations
- AI-powered learning assistant

## Tech Stack
- Python
- OpenAI API

## How to Run
1. Install dependencies:

2. Add your API key in `main.py`

3. Run:
4. 
## Goal
Built as a beginner AI project to learn AI automation and software development.

pip install openai
python main.py
   
