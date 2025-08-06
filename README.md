Financial Data Extractor 📈

A simple yet powerful web application built with Streamlit and LangChain that extracts key financial metrics (Revenue and EPS) from unstructured text like news articles or earnings reports. The app uses the Groq API for incredibly fast AI-powered data extraction.

<img width="1021" height="488" alt="image" src="https://github.com/user-attachments/assets/4d7ca914-61de-4e0a-915e-bd90da1781be" />


Features

AI-Powered Extraction: Leverages a Large Language Model (Llama 3 via Groq) to understand context and pull specific data points.

Key Metrics: Extracts 'Actual' and 'Expected' values for Revenue and Earnings Per Share (EPS).

Simple UI: Clean and intuitive user interface built with Streamlit.

Fast & Efficient: Utilizes the high-speed Groq API for near-instantaneous results.

Structured Output: Presents the extracted data in a clean, easy-to-read table using Pandas.

Tech Stack

Frontend: Streamlit

Backend/Logic: Python

AI/LLM: LangChain with Groq (Llama 3)

Data Handling: Pandas

Environment Variables: python-dotenv

Setup and Installation

Follow these steps to set up and run the project locally.

1. Prerequisites

Python 3.8 or higher

pip package manager

2. Clone the Repository
code
Bash
download
content_copy
expand_less

git clone https://github.com/Karthik-1221/Financial-Data-Extractor.git
cd Financial-Data-Extractor
3. Create a Virtual Environment

It is highly recommended to use a virtual environment to manage project dependencies.

On macOS/Linux:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
python3 -m venv venv
source venv/bin/activate

On Windows:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
python -m venv venv
.\venv\Scripts\activate
4. Install Dependencies

Install all the required libraries using the requirements.txt file.

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
pip install -r requirements.txt
5. Set Up Your API Key

The application requires an API key from Groq to function.

Get a Groq API Key:

Go to the Groq Console.

Sign up or log in.

Navigate to the API Keys section and create a new key. Copy it immediately.

Create a .env file:

In the root directory of the project, create a new file named .env (the leading dot is important).

Add the following line to the file, replacing your_groq_api_key_here with the key you just copied:

code
Code
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
GROQ_API_KEY="your_groq_api_key_here"
▶️ How to Run the App

Once the setup is complete, you can run the Streamlit application with the following command:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
streamlit run app.py

Your web browser should automatically open to the application's URL (usually http://localhost:8501).

📋 How to Use

Launch the application.

Find a financial news article or paragraph containing revenue and EPS figures.

Copy the text and paste it into the text area labeled "Enter financial paragraph:".

Click the "Extract" button.

The extracted data will appear in a table below the button.

Example Text for Testing:

Innovate Corp reported its quarterly earnings today. The company posted revenue of $2.5 billion, surpassing analyst expectations of $2.3 billion. Earnings per share (EPS) came in at $1.10, which was slightly above the forecasted $1.05 per share.

📁 Project Structure
code
Code
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
/financial-data-extractor
├── .env                  # Stores API keys and other secrets (not committed to Git)
├── app.py                # Main Streamlit application file (UI)
├── data_extractor.py     # Contains the LangChain and Groq logic for data extraction
├── requirements.txt      # Lists all Python package dependencies
└── README.md             # This file

Future Improvements

Extract from URL: Add a feature to paste a URL and have the app scrape the article text automatically.

Support More Metrics: Extend the extraction logic to include other key metrics like Net Income, Operating Margin, etc.

Add Visualizations: Display charts comparing estimated vs. actual results.

Robust Error Handling: Implement more specific error handling for API failures or if the LLM returns a malformed JSON.

📄 License

This project is licensed under the MIT License. See the LICENSE file for details.
