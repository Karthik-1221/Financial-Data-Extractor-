<div align="center">

# 📈 Financial Data Extractor

### *Instantly extract key financial metrics from unstructured text using AI.*

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Groq](https://img.shields.io/badge/Groq%20API-00A67E?style=for-the-badge&logo=groq&logoColor=white)](https://console.groq.com/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

Paste in a financial news article or earnings report — AI does the hard work of finding and structuring the numbers.

</div>

---

## ✨ Features

- 🧠 **AI-Powered Extraction** — Leverages Llama 3 via Groq to understand financial context and pull specific data points, not just pattern-match.
- ⚡ **Blazing Fast** — Groq's inference engine delivers near-instantaneous extraction results.
- 📊 **Key Metrics** — Extracts `Actual` and `Expected` values for **Revenue** and **Earnings Per Share (EPS)**.
- 🖥️ **Simple & Clean UI** — Built with Streamlit for an intuitive, zero-friction experience.
- 📋 **Structured Output** — Presents extracted data in a clean, easy-to-read Pandas table.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Framework** | [Streamlit](https://streamlit.io/) |
| **AI / LLM** | [LangChain](https://www.langchain.com/) + [Groq API](https://console.groq.com/) (Llama 3) |
| **Data Handling** | [Pandas](https://pandas.pydata.org/) |
| **Core Language** | Python 3.8+ |
| **Environment** | python-dotenv |

---

## ⚙️ How It Works

```
 User pastes text
       │
       ▼
 LangChain formats the prompt
       │
       ▼
 Groq API runs Llama 3 inference
       │
       ▼
 Structured JSON returned
       │
       ▼
 Pandas parses → Streamlit displays clean table
```

The LLM is prompted to return a strict JSON object containing `revenue_actual`, `revenue_expected`, `eps_actual`, and `eps_expected` — which is then parsed and rendered as a DataFrame.

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+** installed on your system
- A free **Groq API key** from [console.groq.com](https://console.groq.com/)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Karthik-1221/Financial-Data-Extractor.git
cd Financial-Data-Extractor
```

**2. Create and activate a virtual environment**

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
.\venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Set up your API key**

Create a `.env` file in the project root:

```env
GROQ_API_KEY="your_actual_groq_api_key_here"
```

> 💡 Get your free key at [console.groq.com](https://console.groq.com/) — no credit card required.

**5. Run the application**

```bash
streamlit run app.py
```

Your browser will automatically open to `http://localhost:8501`

---

## 📋 How to Use

1. **Launch** the app with `streamlit run app.py`
2. **Find** a financial news snippet or earnings report
3. **Paste** it into the *"Enter financial paragraph:"* text area
4. **Click** the **Extract** button
5. **View** the extracted Revenue and EPS data in a structured table

### Example Input

```
Shares of Global Dynamics Inc. surged 5% in after-hours trading following
a strong earnings report. The industrial giant posted a top-line figure of
$15.7 billion for the quarter, easily clearing the Wall Street consensus
estimate of $15.1 billion. The company's bottom line was also a bright spot,
with an actual earnings per share of $2.50. Analysts had been modeling an EPS
of $2.40 for the period.
```

### Expected Output

| Metric | Actual | Expected |
|--------|--------|----------|
| Revenue | $15.7B | $15.1B |
| EPS | $2.50 | $2.40 |

---

## 📁 Project Structure

```
Financial-Data-Extractor/
├── .env                # API key storage (keep secret — add to .gitignore)
├── app.py              # Main Streamlit application (UI & orchestration)
├── data_extractor.py   # LangChain + Groq extraction logic
├── requirements.txt    # All project dependencies
└── README.md           # You are here!
```

---

## 🗺️ Roadmap

| Feature | Description |
|---------|-------------|
| 🔗 **URL Extraction** | Paste a URL and auto-scrape the article for analysis |
| 📊 **More Metrics** | Extend to Net Income, Operating Margin, Gross Profit, etc. |
| 📈 **Visualizations** | Charts comparing estimated vs. actual financial results |
| 📂 **Batch Processing** | Upload a CSV of paragraphs for bulk extraction |

---

## 👤 Author

**Karthik Boodidha** — Data Scientist & Backend Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthik-boodidha)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Karthik-1221)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=flat-square&logo=codeforces&logoColor=white)](https://codebasics.io/portfolio/Karthik-Boodidha)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/boodidhakarthik)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@learndatasciencewithkarthik)

---

<div align="center">

⭐ **Found this useful? Give the repo a star!**

*Built with Python, LangChain, Groq, and Streamlit.*

</div>
