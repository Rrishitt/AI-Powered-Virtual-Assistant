# Jarvis – Terminal AI Assistant

A lightweight Python-based conversational assistant that uses the OpenAI API to maintain chat history and generate contextual replies. It runs entirely in the terminal, continuously taking user input and responding like a simple chatbot. 

---

## **Features**

* Interactive, continuous chat loop
* Uses OpenAI `gpt-4o` model
* Maintains conversation history using a `messages` list
* Prints assistant replies in a Jarvis-style format
* Minimal, easy-to-extend structure

---

## **How It Works**

1. Imports `OpenAI` client from the OpenAI SDK.
2. Initializes a global `messages` list to store conversation context.
3. Defines a `completion(message)` function that:

   * Appends the user message to history
   * Sends the full history to the `chat.completions` API
   * Retrieves the assistant response
   * Stores it and prints it

4. Runs an infinite `while True:` loop to keep chatting.

---

## **Important Security Note**

**Do NOT hard-code your API key in your script.**
In this code, the key is fully exposed:

```
key = "sk-..."
```

Immediately delete this key and regenerate a new one.

Use environment variables instead:

```bash
export OPENAI_API_KEY="your-key"
```

And load it in Python:

```python
import os
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

---

## **Installation**

### 1. Install dependencies

```bash
pip install openai
```

### 2. Set your API key safely

```bash
export OPENAI_API_KEY="your-key"
```

---

## **Usage**

Run the script:

```bash
python main.py
```

Example interaction:

```
Jarvis: Hi I am Jarvis, How may I help you
User: Hello Jarvis
Jarvis: Hello! How can I assist you today?
```

---

## **File Structure**

```
main.py
```

---


