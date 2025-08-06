# Financial Data Extractor 📈

An intelligent web application that instantly extracts key financial metrics from unstructured text. Paste in a news article or earnings report, and let AI do the hard work of finding the numbers for you.

<img width="1021" height="488" alt="image" src="https://github.com/user-attachments/assets/5dbdc6ac-153d-48f0-9ca0-3c406226e80a" />



##  Features

 **AI-Powered Extraction**: Leverages a Large Language Model (Llama 3 via Groq) to understand context and pull specific data points  
 **Key Metrics**: Extracts 'Actual' and 'Expected' values for Revenue and Earnings Per Share (EPS)  
 **Simple & Clean UI**: An intuitive interface built with Streamlit, making it accessible to everyone  
 **Blazing Fast**: Utilizes the high-speed Groq API for near-instantaneous results  
 **Structured Output**: Presents the extracted data in a clean, easy-to-read table  

---

##  Tech Stack

| Component       | Technology                     |
|----------------|---------------------------------|
| Framework       | Streamlit                      |
| AI / LLM        | LangChain, Groq API (Llama 3)  |
| Data Handling   | Pandas                         |
| Core Language   | Python                         |
| Environment     | python-dotenv                  |

---

##  Getting Started

Follow these steps to set up and run the project on your local machine.

### 1. Prerequisites

Make sure you have **Python 3.8+** installed on your system.

### 2. Clone the Repository

```bash
git clone https://github.com/Karthik-1221/Financial-Data-Extractor.git
cd Financial-Data-Extractor
```
### 3. Set Up a Virtual Environment

```bash
# For macOS/Linux
python3 -m venv venv
source venv/bin/activate

# For Windows
python -m venv venv
.\venv\Scripts\activate
```
### Install Dependencies

pip install -r requirements.txt

### Set Up Your API Key
- Get an API Key: Go to the Groq Console, sign up, and create a new API key.
- Create .env file: In the project's root directory, create a file named .env.
- Add the key:
  GROQ_API_KEY="your_actual_groq_api_key_here"

### Run the Application

streamlit run app.py

Your browser will automatically open to http://localhost:8501/

📋 How to Use
- Launch the application
- Find a financial text (like a news snippet or earnings report)
- Paste it into the "Enter financial paragraph:" text area
- Click the Extract button
- View the extracted data in a neat table below
  
### Example Text for Testing
Shares of Global Dynamics Inc. surged 5% in after-hours trading following a strong earnings report. The industrial giant posted a top-line figure of $15.7 billion for the quarter, easily clearing the Wall Street consensus estimate of $15.1 billion. The company's bottom line was also a bright spot, with an actual earnings per share of $2.50. Analysts had been modeling an EPS of $2.40 for the period.

📁 Project Structure

.
├── .env                # Stores the API key (secret)
├── app.py              # The main Streamlit application file (UI)
├── data_extractor.py   # The data extraction logic with LangChain & Groq
├── requirements.txt    # All project dependencies
└── README.md           # You are here!


### Future Improvements
- 🔗 Extract from URL: Add a feature to paste a URL and scrape the article automatically
- 📊 Support More Metrics: Extend the logic to include Net Income, Operating Margin, etc.
- 📈 Add Visualizations: Display charts comparing estimated vs. actual results
- 📂 Batch Processing: Allow uploading a CSV file of paragraphs to extract data in bulk










