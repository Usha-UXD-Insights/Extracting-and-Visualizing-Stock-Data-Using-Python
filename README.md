📊 Stock Data Extraction & Interactive Visualization
This project demonstrates the ability to combine financial data from multiple sources (Web Scraping and API extraction) to create a unified visual dashboard. The primary focus is comparing GameStop (GME) stock price trends against its historical revenue.

🔍 Methodology
The data pipeline follows these core steps:

Stock Data: Extracted using the yfinance library.

Revenue Data: Scraped from financial websites using BeautifulSoup.

Data Cleaning: Processing strings into float formats and handling missing values.

Visualization: Using a custom make_graph function to generate an interactive dashboard.

📈 Key Features of the Dashboard
Historical Price Analysis: View how stock prices fluctuated over time.

Revenue Comparison: Align price action with actual quarterly earnings.

Automated Scaling: The make_graph function automatically handles axis scaling for different data magnitudes.
