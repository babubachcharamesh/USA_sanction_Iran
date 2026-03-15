# 🇺🇸 US Sanctions on Iran 🇮🇷: Complete Historical Analysis

A comprehensive, interactive Streamlit dashboard documenting the history, economic impact, and humanitarian consequences of United States sanctions on Iran from 1979 to the present day.

## 🌟 Overview
This web application provides an in-depth exploration of one of the longest-running sanctions regimes in modern history. Through interactive timelines, economic data visualizations, and thoroughly sourced research, it breaks down the complex effects of the US sanctions across multiple dimensions: Economic, Humanitarian, Social, and Political.

## ✨ Features
- **Interactive Timeline**: Filter and explore key sanction events across 7 distinct historical phases.
- **Economic Impact Analysis**: Visualizes the decline in GDP per capita, drop in oil exports, currency devaluation, and rising inflation.
- **Humanitarian Crisis**: Details the critical shortages of essential medicines and the impact on public health.
- **Social & Cultural Effects**: Examines the erosion of the middle class, effects on education, and cultural isolation.
- **Political Consequences**: Analyzes the geopolitical response and domestic political shifts.
- **Data Visualizations**: Interactive charts built with Plotly.
- **Complete Source Library**: A comprehensive bibliography with verifiable citations, exportable to APA and BibTeX formats.

## 🚀 Deployment on Streamlit Community Cloud
This application is entirely deployment-ready for [Streamlit Community Cloud](https://streamlit.io/cloud).

### Deployment Steps:
1. **Push to GitHub**: Ensure all project files (`main.py`, `requirements.txt`, and this `README.md`) are committed and pushed to a GitHub repository.
2. **Log into Streamlit**: Go to [share.streamlit.io](https://share.streamlit.io/) and authorize your GitHub account.
3. **Deploy App**: Click the **"New app"** button.
4. **Configure App**: 
   - **Repository**: Select your GitHub repository.
   - **Branch**: `main` (or the branch you've used).
   - **Main file path**: `main.py`
5. **Click Deploy!** Streamlit Cloud will automatically find the `requirements.txt` file, install the needed dependencies, and launch your application for the public to view.

## 🛠️ Local Installation & Usage
To run the dashboard on your local machine:

1. Clone the repository and navigate to the directory:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. Install the necessary dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: This project also supports `uv` through the included `pyproject.toml` file.)*

3. Run the Streamlit app:
   ```bash
   streamlit run main.py
   ```

4. The dashboard will be accessible in your web browser at `http://localhost:8501`.

## 📦 Requirements
- `streamlit`
- `pandas`
- `plotly`

## ⚠️ Disclaimer
This application presents publicly available information from authoritative sources including the Congressional Research Service, World Bank, IMF, UN agencies, and peer-reviewed academic journals. Data is current as of March 2025. This application does not constitute policy advocacy.
