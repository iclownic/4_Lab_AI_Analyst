# 4_Lab_AI_Analyst

**AI-powered data analytics assistant**

## Project Description
This project is a prototype of an AI-powered data analytics assistant developed as part of Laboratory Work #4. Its purpose is to simplify data analysis by combining Python tools with a Large Language Model (LLM).

The assistant works with mobile application data and uses Pandas for data processing and calculations, while the Gemini API is used to interpret results and generate analytical insights.

## Implemented Features
The assistant includes three main features:
1. **Automated Exploratory Data Analysis (EDA)** – analyzes dataset structure, data types, missing values, duplicates, and statistical characteristics.
2. **Hypothesis Generation** – generates analytical hypotheses based on calculated metrics and suggests ways to verify them.
3. **Executive Summary Generation** – creates a concise summary of key metrics, observations, and recommendations.

## Technologies Used
- `Python`
- `Pandas`
- `NumPy`
- `Google Colab`
- `Google Gemini API`
- `google-genai`

## Project Files
- `4_Lab_Pashkevych_IK33.ipynb` – [Open Notebook](./4_Lab_Pashkevych_IK33.ipynb). – Jupyter Notebook containing the assistant's implementation and testing.
- `prompts.md` – documentation of the prompts used in the project.

## Installation and Usage
1. Open the notebook `4_Lab_Pashkevych_IK33.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Install the required libraries by running the installation cell.
3. Obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey).
4. In Google Colab, open **Secrets** and add a secret named `GEMINI_API_KEY` with your API key as its value. Enable notebook access to this secret.
5. Upload the required CSV dataset files when prompted by the notebook.
6. Run the notebook cells in order to load the data, connect to the Gemini model, and use the assistant's features.

**Note:** The API key should be stored in Google Colab Secrets and must not be shared or uploaded to GitHub.
