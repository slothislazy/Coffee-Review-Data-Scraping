# Coffee Review Scraper

Web scraper and parser for coffee reviews from [Coffee Review](https://www.coffeereview.com/).

## Contents

| File | Description |
|---|---|
| `00_Coffee_Review_Full_Scrape_and_Parse.ipynb` | Notebook that fetches review URLs from the sitemap, downloads each review page, and parses the structured fields. |
| `Data/coffee_review_raw_texts.csv` | Raw review text per URL (11 MB). |
| `Data/coffee_reviews_parsed.csv` | Parsed structured dataset, 9,009 rows × 16 columns (20 MB). |

## Dataset structure

`coffee_reviews_parsed.csv` contains 9,009 rows and 16 columns, organized into four field groups:

- **Identifiers:** URL, roaster, coffee name, review date
- **Categorical:** country of origin, roast level
- **Numerical scores:** overall rating, Aroma, Acidity, Body, Flavor, Aftertaste
- **Free text:** Blind Assessment, Notes, Who Should Drink It, Bottom Line

The corpus spans February 1997 through March 2026 and covers 46 distinct countries of origin.

## Reproducing the scrape

1. Open `00_Coffee_Review_Full_Scrape_and_Parse.ipynb` in Jupyter.
2. Run the cells in order. The notebook is rate-limited at one request per second to respect the source site.
3. Outputs are written to `Data/`.

## License and use

The scraping code is provided for academic and research purposes. The scraped review text remains the intellectual property of Coffee Review and its contributors; redistributing the CSVs may be subject to the source site's terms of service. Please cite the original site if you publish work derived from this data.
