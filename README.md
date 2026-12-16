
# Truck Price Web Scraping & Data Extraction

A Python-based web scraping project to collect truck specifications and pricing information from CarDekho and store the extracted data in CSV format.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Jupyter Notebook
- CSV
- JSON

## Features

- Extracts truck specifications and pricing details.
- Handles HTTP requests and structured responses.
- Performs multi-page data extraction.
- Stores extracted information in CSV files.
- Prepares structured data for further analysis.

## Project Structure

```text
truck-price-web-scraping/
│
├── .ipynb_checkpoints/
│
├── README.md
├── truck-20-to-30-lakhs.csv
├── truck-details.html
├── truck_sample_html.csv
└── webscrapping-html.ipynb
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/francisakashx/truck-price-web-scraping.git
   ```

2. Install the required libraries:

   ```bash
   pip install requests beautifulsoup4 pandas
   ```

3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook webscrapping-html.ipynb
   ```

4. Run the notebook cells to explore the scraping workflow.

## Output

The extracted truck information is stored in CSV files for further analysis and comparison.

## Author

**Francis Akash X**

GitHub: [francisakashx](https://github.com/francisakashx)
