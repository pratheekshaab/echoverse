EchoVerse - AI-Powered Audiobook Creation Tool 🎧
EchoVerse is a Streamlit-based web application that transforms user-provided text into expressive, AI-generated audiobooks. It leverages a powerful Hugging Face language model to adapt text into different tones and uses a local SpeechT5 model for high-quality, customizable text-to-speech conversion. The goal is to make content more accessible and engaging for everyone.

✨ Key Features
AI Tone Adaptation: Rewrite your text into a variety of tones (e.g., neutral, suspenseful, inspiring) using the ibm-granite-3.2-2b-instruct model.

SpeechT5 Synthesis: Generate high-quality, neural text-to-speech audio with multiple distinct voice profiles.

User-Friendly UI: A clean and intuitive Streamlit interface with a soft, pastel color theme.

File Uploads: Easily convert text from .txt or .pdf files.

Downloadable Audio: Download the generated audio in WAV format for offline use.

Real-time Comparison: View the original and rewritten text side-by-side for easy verification.

🔧 Technology Stack
Frontend: Streamlit

Backend: Python

Text Rewriting: Hugging Face's ibm-granite-3.2-2b-instruct model

Text-to-Speech: Hugging Face's system tts model

Audio Processing: pydub and FFmpeg
🚀 Getting Started
Follow these steps to set up and run the EchoVerse application on your local machine.

1. Clone the Repository
First, clone this project to your local machine using Git:

Bash

git clone https://github.com/your-username/EchoVerse.git
cd EchoVerse
(Replace your-username with your actual GitHub username)

2. Set Up the Virtual Environment
Create a virtual environment to manage project dependencies and activate it.

Bash

python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
3. Install Dependencies
Install all the required Python libraries.

Bash

pip install -r requirements.txt
To do this, you'll need to create a requirements.txt file first. You can generate it by running pip freeze > requirements.txt after installing all your libraries.

4. Configure FFmpeg
This project uses FFmpeg for audio processing. You must download FFmpeg and add its bin directory to your system's PATH.

Download a BtbN FFmpeg build for Windows.

Extract the contents to a folder like C:\ffmpeg.

Add the path C:\ffmpeg\bin to your system's environment variables.

5. Configure Hugging Face Token
Create a .env file in the project's root directory and add your Hugging Face access token for authentication.

Ini, TOML

HF_API_TOKEN="your_huggingface_access_token"
6. Run the Application
Finally, run the Streamlit application from your terminal.

Bash

streamlit run app.py
The application will open in your web browser, and you can start generating audiobooks!
