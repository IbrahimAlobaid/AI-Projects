# LaTeX OCR with Qwen 3.5

This project leverages **Qwen 3.5** and **Streamlit** to create a powerful LaTeX OCR application that converts images of mathematical equations into clean, renderable LaTeX code.

## Features

- **High Accuracy**: Uses Qwen 3.5 Vision capabilities for precise mathematical symbol recognition.
- **Real-time Rendering**: Instantly preview the extracted LaTeX using Streamlit's native LaTeX support.
- **Clean Output**: Automatically strips unnecessary document preambles and formatting.
- **Simple UI**: Easy-to-use sidebar for image uploads and result management.

## Installation and Setup

### 1. Setup Ollama

Ensure you have [Ollama](https://ollama.com/) installed and running.

**Pull the Qwen 3.5 model**:
```bash
ollama pull qwen3.5:4b
```

### 2. Run with `uv`

We recommend using [`uv`](https://github.com/astral-sh/uv) for fast, reliable Python package management.

**Clone the repository**:
```bash
git clone <your-repo-url>
cd LaTeX-OCR-with-Llama
```

**Run the application directly**:
You can run the app without manually creating a virtual environment using `uv run`:

```bash
uv run --with streamlit --with ollama --with Pillow streamlit run app.py
```

Alternatively, if you have a `requirements.txt`:
```bash
uv pip install -r requirements.txt
uv run streamlit run app.py
```

## Usage

1. Start the Streamlit app.
2. Upload an image containing a mathematical equation (PNG, JPG, or JPEG) via the sidebar.
3. Click **"Extract LaTeX 🔍"**.
4. Copy the raw LaTeX code or view the rendered output in the main area.

## Requirements

- Python 3.10+
- Ollama (running locally)
- Streamlit
- Pillow

---

## Contribution

Contributions are welcome! Please fork the repository and submit a pull request with your improvements.

Made with ❤️ using Qwen 3.5 Model.