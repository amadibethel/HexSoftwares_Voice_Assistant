# Voice Assistant (Python)

A custom voice assistant built using Python that listens to user commands and performs tasks such as opening websites, telling time, searching the web, and more.

---

## Project Overview

This project demonstrates how to build a simple voice-controlled assistant using Python. It uses speech recognition to understand commands and text-to-speech to respond—similar in concept to assistants like Siri, Alexa, and Google Assistant.

---

## Objective

To develop a voice assistant that:
- Listens to voice commands
- Converts speech to text
- Executes tasks based on commands
- Responds using speech output

---

## Features

- Voice command recognition
- Text-to-speech responses
- Open websites (Google, YouTube, GitHub)
- Tell current time and date
- Perform web searches
- Wikipedia search integration
- Exit command support

---

## Technologies Used

- Python
- SpeechRecognition
- pyttsx3
- PyAudio
- datetime
- webbrowser
- wikipedia

---

## Getting Started

### Prerequisites

Make sure you have Python installed (Python 3.x).

Install required dependencies:

```bash
pip install -r requirements.txt


---

# **.gitignore**

```gitignore
# Python cache
__pycache__/
*.py[cod]
*$py.class

# Virtual environment
.venv/
venv/
env/

# Distribution / packaging
build/
dist/
*.egg-info/

# IDE files
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db

# Logs
*.log

# Environment variables
.env

# Jupyter Notebook checkpoints
.ipynb_checkpoints/

# PyAudio temporary files (optional)
*.wav

# Testing
.pytest_cache/

# Coverage reports
htmlcov/
.coverage

