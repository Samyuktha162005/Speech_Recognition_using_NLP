🗣️Speech Recognition using NLP

This project demonstrates how to convert spoken audio into text and apply Natural Language Processing (NLP) techniques to analyze it. It combines **Speech Recognition** and **spaCy NLP** for a basic yet powerful pipeline.

📌Features

- Converts `.wav` audio files into text using Google's Speech Recognition API
- Extracts:
  - Named Entities (e.g., names, dates, places)
  - POS (Part-of-Speech) tags for each word
- Lightweight and beginner-friendly

🧠Technologies Used

- Python 3.x
- [SpeechRecognition](https://pypi.org/project/SpeechRecognition/)
- [spaCy](https://spacy.io/)
- Pretrained spaCy model: `en_core_web_sm`
- Jupyter Notebook

🗂️File Structure

├── Speech_Recognition_using_NLP.ipynb   # Main Jupyter Notebook
├── harvard.wav                          # Sample audio file
└── README.md                            # Project description


📥Installation

Install the required libraries using:

pip install SpeechRecognition spacy
python -m spacy download en_core_web_sm


🚀How to Use

1. Add your audio file: Ensure it's in `.wav` format. A sample `harvard.wav` file is provided.
2. Run the notebook:
   - Opens and reads the `.wav` file
   - Uses Google's STT (speech-to-text) to transcribe audio
   - Applies spaCy to extract:
     - Named entities
     - POS tags (noun, verb, etc.)
3. Check the printed output:
   - Transcript from the audio
   - Entity recognition and POS tagging details

💻Code Overview

import speech_recognition as sr
import spacy

# Load NLP model
nlp = spacy.load("en_core_web_sm")
recognizer = sr.Recognizer()

def recognize_speech_from_file(file_path):
    ...
    return text

def process_text(text):


🎯 Sample Output

🎧Processing audio file: harvard.wav
📝Recognized Text: The stale smell of old beer lingers...

🔍Named Entities:
 - Harvard (ORG)

🧩Tokens:
 - The: DET
 - stale: ADJ
 - smell: NOUN


💡Future Enhancements

- Support for real-time microphone input
- Language detection and multilingual processing
- Offline recognition using CMU Sphinx or Whisper
- Add UI with Streamlit or Flask for end users
