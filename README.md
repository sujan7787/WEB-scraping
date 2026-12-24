# IPL Auction Web Scraping

Collects the IPL 2022 auction tables from [iplt20.com](https://www.iplt20.com/auction/2022) with Requests and BeautifulSoup, and saves them as CSV with pandas.

| Notebook | What it collects |
|---|---|
| [tataiplwebscraping.ipynb](tataiplwebscraping.ipynb) | Team summary: funds remaining, overseas players, squad size |
| [webscrap.ipynb](webscrap.ipynb) | Team summary and the top buys: team, player, role, price |

## Run

```bash
pip install jupyter requests beautifulsoup4 lxml pandas
jupyter notebook
```

The code depends on the page layout at the time it was written, so it may need changes if the website changes.

## Author

Sujan Aryal · [GitHub](https://github.com/sujan7787)
