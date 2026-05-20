# LangChain YouTube & Website Summarizer App

This project is a Streamlit-based Generative AI application that summarizes content from:

- YouTube videos
- Website URLs

using **LangChain**, **Groq LLMs**, and modern LangChain document loaders.

The application extracts content from URLs and generates concise summaries using Large Language Models.

---

# Features

- YouTube Video Summarization
- Website Content Summarization
- Groq LLM Integration
- LangChain Document Loaders
- Stuff Documents Chain
- Streamlit User Interface
- URL Validation
- Modern LangChain Architecture

---

# Tech Stack

- Python
- Streamlit
- LangChain
- LangChain Core
- LangChain Community
- LangChain Classic
- Groq API
- Llama 3.3 70B Versatile
- YouTube Transcript Loader
- Unstructured URL Loader

---

# Project Structure

```text
langchain-youtube-website-summarizer-app/
│
├── app.py
├── README.md
├── requirements.txt
├── .gitignore
│
├── screenshots/
│   ├── home.png
│   ├── youtube_summary.png
│   └── website_summary.png
│

```

---

# Application Architecture

```text
YouTube URL / Website URL
              ↓
      LangChain Loaders
              ↓
      Extracted Content
              ↓
     Stuff Documents Chain
              ↓
          Groq LLM
              ↓
       Generated Summary
              ↓
         Streamlit UI
```

---

# Screenshots

## Home Screen

![Home](screenshots/home.png)

---

## YouTube Video Summarization

![YouTube Summary](screenshots/youtube_summary.png)

---

## Website Summarization

![Website Summary](screenshots/website_summary.png)

---

# Installation

## Clone Repository

```bash
git clone https://github.com/shaik-zaid/langchain-youtube-website-summarizer-app.git
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run the Application

```bash
streamlit run app.py
```

---

# How It Works

## YouTube Summarization

- Extracts transcript from YouTube videos
- Loads transcript using `YoutubeLoader`
- Sends content into LangChain summarization chain
- Generates concise summary using Groq LLM

---

## Website Summarization

- Extracts webpage content using `UnstructuredURLLoader`
- Processes extracted text
- Sends content to LLM summarization pipeline
- Returns summarized output

---

# Important Concepts Used

- LangChain Document Loaders
- ChatPromptTemplate
- Stuff Documents Chain
- LLM Orchestration
- Prompt Engineering
- Streamlit Applications
- Groq LLM Integration
- URL Validation

---

# What I Learned

Through this project, I explored:

- LangChain document loaders
- YouTube transcript extraction
- Website content ingestion
- LLM-based summarization workflows
- Streamlit frontend integration
- Modern LangChain APIs
- Handling deprecated LangChain imports
- Prompt orchestration and summarization pipelines

One of the most interesting learnings was understanding how external content sources can be converted into structured LLM workflows using LangChain.

---

# Future Improvements

- Multi-language summarization
- PDF summarization support
- Map Reduce summarization
- Refine chain summarization
- Download summary as PDF
- Chat with summarized content
- RAG-based contextual summarization

---

# Author

Shaik Zaid

---

# License

This project is for learning and educational purposes.