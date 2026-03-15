# Qwen 3.5 OCR

A simple OCR (Optical Character Recognition) application that uses the Qwen 3.5:4b vision model to extract structured text from images. Built with Streamlit and Ollama.

## Features

- Upload images (PNG, JPG, JPEG) for text extraction
- Uses Qwen 3.5:4b vision model via Ollama for accurate OCR
- Displays extracted text in structured Markdown format
- Clear button to reset results
- Responsive interface with sidebar for upload controls

## Requirements

- Python 3.8+
- [uv](https://github.com/astral-sh/uv) (Python package installer)
- [Ollama](https://ollama.ai/) with Qwen 3.5:4b model installed

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd qwen_ocr
   ```

2. Install dependencies using uv:
   ```bash
   uv venv
   uv pip install -r requirements.txt
   ```

3. Install Ollama and pull the Qwen 3.5:4b model:
   ```bash
   # Install Ollama (if not already installed)
   curl -fsSL https://ollama.ai/install.sh | sh
   
   # Pull the Qwen 3.5:4b model
   ollama pull qwen3.5:4b
   ```

## Usage

1. Start the application:
   ```bash
   uv run streamlit run app.py
   ```

2. Open your web browser to the provided URL (typically http://localhost:8501)

3. Upload an image using the sidebar file uploader

4. Click "Extract Text" to process the image

5. View the extracted structured text in the main area

6. Use the "Clear" button to reset the results

## How It Works

The application uses:
- **Streamlit** for the web interface
- **Ollama** to run the Qwen 3.5:4b vision model locally
- **PIL (Pillow)** for image handling

When you upload an image and click "Extract Text", the app sends the image to the Qwen 3.5:4b model via Ollama with a prompt to extract and structure the text content. The model returns the extracted text in Markdown format, which is then displayed in the application.

## Notes

- Make sure Ollama is running in the background (`ollama serve`)
- The first extraction may take longer as the model loads into memory
- For best results, use clear, high-contrast images with legible text