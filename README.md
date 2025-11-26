# AI & Data Science Portfolio

Welcome to my AI and Data Science portfolio! This repository showcases my skills in Web Scraping, Sentiment Analysis, and building AI-powered Chatbots using modern tools and frameworks.

## 🚀 Projects Overview

This portfolio contains a comprehensive Jupyter Notebook (`assiment_innovate_ai_yossapon.ipynb`) that demonstrates solutions to three key challenges:

### 1. Web Scraping 🕸️
**Goal**: Extract business data from YellowPages Thailand.
- **Tools**: Selenium, BeautifulSoup, Pandas.
- **Features**:
  - Automated navigation and pagination handling.
  - Extraction of business details (Name, Address, Phone, Category, Map Link).
  - Data cleaning and export to CSV.

### 2. Sentiment Analysis 📊
**Goal**: Analyze Thai text sentiment using a pre-trained language model.
- **Tools**: Hugging Face Transformers (`wangchanberta`), PyTorch, Scikit-learn.
- **Features**:
  - Fine-tuned model for Thai sentiment classification (Positive, Neutral, Negative).
  - Performance evaluation using Accuracy, Precision, Recall, and F1-Score.
  - Confusion Matrix visualization.

### 3. Chatbot with Memory 🤖
**Goal**: Build a conversational AI with state management.
- **Tools**: LangGraph, LangChain, OpenAI GPT-4o, Gradio.
- **Features**:
  - State preservation using `MemorySaver`.
  - Interactive chat interface powered by Gradio.
  - Integration with OpenAI's powerful language models.

## 🛠️ Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/ai-data-science-portfolio.git
   cd ai-data-science-portfolio
   ```

2. **Install dependencies**:
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up Environment Variables**:
   Create a `.env` file in the root directory and add your OpenAI API key:
   ```env
   OPENAI_API_KEY=your_api_key_here
   ```

4. **Run the Notebook**:
   ```bash
   jupyter notebook assiment_innovate_ai_yossapon.ipynb
   ```

## 📂 Files
- `assiment_innovate_ai_yossapon.ipynb`: Main notebook containing all code and explanations.
- `requirements.txt`: List of Python dependencies.
- `yellowpages_data.csv`: (Generated) Output file from the web scraping task.
- `rawdata_sentiment .csv`: (Required) Input data for sentiment analysis.

## 👤 Author
**Yossapon**
- [GitHub Profile](https://github.com/yourusername)

---
*This project was created as part of an AI Innovation assignment.*
