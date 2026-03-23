---
title: Ai based News Translator & summarizer using Groq
emoji: 📰
colorFrom: blue
colorTo: red
sdk: streamlit
sdk_version: 1.30.0
app_file: app.py
pinned: false
short_description: AI-powered news summarization and translation tool
---

# 📰 Ai based News Translator & summarizer using Groq

A Streamlit-based web application that leverages the Groq API (using the **Llama 3** model) to provide concise summaries and accurate translations of news articles. Users can input article URLs or paste text directly to get insights in their preferred language.

## ✨ Features

-   **Dual Input Methods:**
    -   **URL:** Automatically fetches and extracts content from news websites using `BeautifulSoup`.
    -   **Text:** Paste article text directly for processing.
-   **Smart Summarization:** Generates a concise 100-150 word summary in English.
-   **Multi-language Translation:** Translates the summary into:
    -   **Indian Languages:** Telugu, Hindi, Tamil, Bengali, Marathi
    -   **International Languages:** French, Spanish, German, Chinese, Japanese, Korean
-   **Clean UI:** Built with Streamlit for a responsive and easy-to-use interface.

## 🛠️ Setup & Installation

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd News-summarize-and-translation
    ```

2.  **Install Dependencies**
    Ensure you have Python installed, then run:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Configuration**
    Create a `.env` file in the root directory (or copy `.env.example`):
    ```bash
    cp .env.example .env
    ```
    Then, open `.env` and paste your Groq API key:
    ```env
    API_KEY=your_groq_api_key_here
    ```

4.  **Run the Application**
    ```bash
    streamlit run app.py
    ```

## 📂 Project Structure

```
News-summarize-and-translation/
├── app.py                 # Main application logic (Streamlit UI & Processing)
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (API Key)
└── README.md              # Project documentation
```

## ⚙️ Configuration

-   **API Key:** This project requires a valid Groq API key set as `API_KEY` in the `.env` file.
-   **Model:** Currently configured to use `llama-3.3-70b-versatile`.

## 🔒 Security Note

-   **API Keys:** Never commit your `.env` file to version control.
-   **Git Ignore:** Ensure `.env` is listed in your `.gitignore` file.

---
*Built with [Streamlit](https://streamlit.io) and [Groq](https://groq.com)*
