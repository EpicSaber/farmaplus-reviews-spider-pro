[Farmaplus Reviews Spider Pro](https://apify.com/getdataforme/farmaplus-reviews-spider-pro?fpr=data)

# Farmaplus Reviews Spider Pro

Farmaplus Reviews Spider Pro is a powerful Apify Actor designed to scrape customer reviews from Farmaplus product pages. It extracts detailed review data, including ratings, titles, texts, and reviewer information, enabling businesses and researchers to gather authentic feedback for analysis. This tool ensures reliable data collection through advanced proxy configurations, making it ideal for market research and competitive intelligence.

## Features

- **Comprehensive Review Extraction**: Scrapes ratings, titles, review texts, reviewer names, dates, and verification status from product pages.
- **Multi-URL Support**: Handles multiple product URLs in a single run for efficient batch processing.
- **Proxy Integration**: Utilizes residential proxies to bypass restrictions and ensure undetected scraping.
- **Structured JSON Output**: Delivers clean, machine-readable data for easy integration into analytics tools.
- **High Reliability**: Built with error handling to manage dynamic web elements and maintain data accuracy.
- **Fast Performance**: Optimized for speed, processing reviews quickly without compromising quality.
- **Apify Store Ready**: Seamlessly integrates with Apify's ecosystem for scheduling, monitoring, and exporting.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | An array of URLs pointing to Farmaplus product pages from which to scrape reviews. At least one URL is required. | ["[https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p](https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p)"] |
| proxy | object | No | Configuration for proxy settings, including Apify Proxy usage, groups, and country. Defaults to residential proxies in the US. | {"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"], "apifyProxyCountry": "US"} |

## Example Usage

To run the Actor, provide input in JSON format. Here's an example input:

```
{
  "Urls": [
    "https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p"
  ],
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "US"
  }
}
```

Example output (array of review objects):

```
[
  {
    "productId": "9217",
    "reviewId": "934e8360-5414-11f0-b37f-d6d64d665240",
    "rating": 5,
    "title": "Precios buenos",
    "text": "Muy buenos precios",
    "reviewerName": "María esperanza Aguilar alva",
    "date": "06/28/2025 11:39:46",
    "verifiedPurchaser": false,
    "approved": true,
    "crawled_date": "2026-01-14 16:15:19"
  }
]
```

## Use Cases

- **Market Research**: Analyze customer sentiment and trends for pharmaceutical products.
- **Competitive Intelligence**: Compare review data across similar products to identify strengths and weaknesses.
- **Price Monitoring**: Track feedback related to pricing and value for products.
- **Content Aggregation**: Collect reviews for content creation, such as blog posts or reports.
- **Academic Research**: Gather data for studies on consumer behavior in e-commerce.
- **Business Automation**: Automate review monitoring for quality control and customer service improvements.

## Installation and Usage

1. Search for "Farmaplus Reviews Spider Pro" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters (e.g., URLs and proxy settings).
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The Actor outputs an array of JSON objects, each representing a single review. Key fields include:

- `productId`: Unique identifier for the product.
- `reviewId`: Unique identifier for the review.
- `rating`: Numerical rating (e.g., 1-5).
- `title`: Review title.
- `text`: Full review content.
- `reviewerName`: Name of the reviewer.
- `date`: Date and time of the review.
- `verifiedPurchaser`: Boolean indicating if the reviewer is a verified purchaser.
- `approved`: Boolean indicating if the review is approved.
- `crawled_date`: Timestamp when the data was scraped.

This structured format ensures easy parsing and integration with databases or analytics tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---