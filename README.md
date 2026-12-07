# Indian Banking Complaints & Resolution Analytics

## Description

This Python data analysis capstone explores how a bank receives and resolves customer complaints across UPI, credit cards, savings accounts, personal loans, and ATM services. The project examines monthly complaint trends, resolution times, service-level agreement (SLA) breaches, and how resolution delays relate to customer satisfaction. The goal is to identify where frequent complaints and repeated delays overlap so the bank can prioritise service improvements.

The project uses `Indian_Banking_Complaints.csv`, a synthetic dataset generated for this capstone. It covers 10 Indian cities from January 2024 to December 2025 and contains 5,050 rows, 20 columns, and 5,000 unique complaints. Key fields include product, issue, submission channel, complaint status, resolution days, SLA target, and customer satisfaction score.

## Getting Started

### Dependencies

- Google Colab or Jupyter Notebook
- Python 3
- pandas for data cleaning and analysis
- Matplotlib and Seaborn for visualisations

### Installing

1. Download the project notebook and `Indian_Banking_Complaints.csv`.
2. Open the notebook in Google Colab and upload the CSV using the **Files** panel. If you use Jupyter, place the CSV in the same folder as the notebook.
3. If you are running locally, install the required libraries.

```bash
pip install pandas matplotlib seaborn
```

### Executing program

1. Run the notebook cells from top to bottom.
2. Load the CSV and inspect its shape, data types, summary statistics, missing values, and duplicates.
3. Clean the data by removing exact duplicates, standardising channel labels, and converting date columns.
4. Analyse complaint trends, resolution times, SLA breach rates, and customer satisfaction.
5. Add a short interpretation below each chart and summarise the findings and recommendations.

## Help

- **CSV file not found** — Check that the filename and path in the notebook match the uploaded file. In Colab, upload the file again if the runtime resets.
- **Blank resolution dates or durations** — Check the complaint status. These fields are expected to be blank for open and in-progress cases.
- **Unexpected complaint totals** — Check for exact duplicates and use `complaint_id` when counting unique cases.

## Authors

Kalyani Sundaram S.

## Version History

- **0.1 — In progress**
  - Defined the business problem and selected the dataset.
  - Outlined the data cleaning, analysis, and visualisation workflow.

## Acknowledgments 
Dataset Title: Indian Banking Complaints  
Source: https://github.com/kalyanisundarams93/Data-Analysis-using-Python/raw/refs/heads/main/Raw%20Dataset/Indian_Banking_Complaints.csv  
Dataset Format: CSV (Comma-Separated Values)  
Dataset Size: Approximately 5000 datas  
Year / Timeline: 2024-2025  
Dataset Type: Banking Customer complaint records  
