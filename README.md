# AI Projects

A collection of AI-powered projects using Qwen 3.5 vision model with Ollama and Streamlit.

## Projects

### 1. qwen_ocr
A simple OCR application that uses the Qwen 3.5:4b vision model to extract structured text from images.

**Features:**
- Upload images (PNG, JPG, JPEG) for text extraction
- Uses Qwen 3.5:4b vision model via Ollama
- Displays extracted text in structured Markdown format

**To run:**
```bash
cd qwen_ocr
uv run streamlit run app.py
```

### 2. LaTeX_Qwen3.5
A LaTeX OCR application that converts images of mathematical equations into clean, renderable LaTeX code.

**Features:**
- High accuracy mathematical symbol recognition
- Real-time LaTeX rendering
- Clean output

**To run:**
```bash
cd LaTeX_Qwen3.5
uv run streamlit run app.py
```

## Requirements

- Python 3.8+
- [uv](https://github.com/astral-sh/uv)
- [Ollama](https://ollama.ai/) with Qwen 3.5:4b model installed

## Setup Ollama

```bash
ollama pull qwen3.5:4b
```
