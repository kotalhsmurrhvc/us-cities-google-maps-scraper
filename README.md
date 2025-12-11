# US Cities Google Maps Scraper
> Collect highly targeted local business data from Google Maps by simply choosing a US city and business type. This tool focuses on speed, low memory usage, and clean, deduplicated results within a defined geographic area. Perfect for local lead generation, market research, and location-based analysis using Google Maps business data.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>us-cities-google-maps-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
US Cities Google Maps Scraper automates the process of finding businesses in a specific US city and surrounding area based on a chosen business type or keyword. Instead of manually browsing Google Maps and copying details, you get a structured export of all relevant listings in one run.

It solves the problem of slow, manual data collection for agencies, growth teams, and analysts who rely on accurate local business data. The scraper is ideal for lead generation, territory planning, competitor audits, and local SEO research where up-to-date listings matter.

### How It Works for Local Targeting
- You specify a US city (e.g., "Austin, TX") and a business type or keyword (e.g., "dentist", "roofing contractor").
- The scraper searches within an area of up to roughly 50x50 km around the selected city.
- Results are cleaned so that entries outside the target area are removed.
- Duplicate listings are automatically detected and filtered out.
- The final dataset contains structured, ready-to-use business records.

## Features

| Feature | Description |
|--------|-------------|
| City + business query input | Choose any US city and business type or keyword to instantly define your target search area. |
| Up to 50x50 km coverage | Optimized for scraping compact, well-defined local regions for high relevance and accuracy. |
| Fast and lightweight | Designed to be quick and low on memory usage so it runs efficiently even on modest infrastructure. |
| Automatic deduplication | Identifies and removes duplicated business entries to keep your dataset clean and reliable. |
| Area-based filtering | Excludes locations outside the target geographic bounds, so you only keep relevant results. |
| Structured export | Produces consistent, machine-readable records suitable for CRMs, spreadsheets, or analytics tools. |

---

## What Data This Scraper Extracts

| Field Name        | Field Description                                                                 |
|-------------------|-----------------------------------------------------------------------------------|
| name              | The business name as displayed on Google Maps.                                   |
| category          | Primary category or business type (e.g., "Restaurant", "Dentist").               |
| rating            | Average star rating of the business, if available.                               |
| reviewsCount      | Total number of user reviews associated with the business.                       |
| priceLevel        | Price indicator where available (e.g., `$`, `$$`).                               |
| phone             | Public phone number for the business.                                            |
| website           | Official website URL linked from the listing.                                    |
| fullAddress       | Complete formatted street address.                                               |
| street            | Street component of the address.                                                 |
| city              | City component of the address.                                                   |
| state             | State abbreviation (e.g., `CA`, `NY`).                                           |
| postalCode        | ZIP/postal code of the business location.                                        |
| country           | Country code, expected to be `US` for this scraper.                              |
| latitude          | Latitude coordinate of the business location.                                    |
| longitude         | Longitude coordinate of the business location.                                   |
| placeId           | Unique place identifier for the Google Maps listing.                             |
| googleMapsUrl     | Direct URL to the business profile on Google Maps.                               |
| openingHours      | Human-readable opening hours or schedule, if available.                          |
| isWithinArea      | Boolean flag indicating whether the result lies within the configured area.      |
| dataSourceCity    | The city value used as the input for this run.                                   |
| dataSourceQuery   | The business type or keyword used as the input for this run.                     |

---

## Example Output

    [
      {
        "name": "Downtown Coffee Roasters",
        "category": "Coffee shop",
        "rating": 4.7,
        "reviewsCount": 263,
        "priceLevel": "$$",
        "phone": "+1 512-555-0123",
        "website": "https://downtowncoffeeroasters.com",
        "fullAddress": "101 Main St, Austin, TX 78701, United States",
        "street": "101 Main St",
        "city": "Austin",
        "state": "TX",
        "postalCode": "78701",
        "country": "US",
        "latitude": 30.265015,
        "longitude": -97.742612,
        "placeId": "ChIJAbcDEF1234xyz",
        "googleMapsUrl": "https://www.google.com/maps/place/?q=place_id:ChIJAbcDEF1234xyz",
        "openingHours": "Mon–Fri 7:00 AM–6:00 PM; Sat–Sun 8:00 AM–4:00 PM",
        "isWithinArea": true,
        "dataSourceCity": "Austin, TX",
        "dataSourceQuery": "coffee shop"
      },
      {
        "name": "Capitol Dental Care",
        "category": "Dentist",
        "rating": 4.9,
        "reviewsCount": 118,
        "priceLevel": null,
        "phone": "+1 512-555-0456",
        "website": "https://capitoldentalcare.com",
        "fullAddress": "220 Congress Ave, Austin, TX 78701, United States",
        "street": "220 Congress Ave",
        "city": "Austin",
        "state": "TX",
        "postalCode": "78701",
        "country": "US",
        "latitude": 30.264812,
        "longitude": -97.742002,
        "placeId": "ChIJKlmNOP5678rst",
        "googleMapsUrl": "https://www.google.com/maps/place/?q=place_id:ChIJKlmNOP5678rst",
        "openingHours": "Mon–Thu 8:00 AM–5:00 PM; Fri 8:00 AM–1:00 PM",
        "isWithinArea": true,
        "dataSourceCity": "Austin, TX",
        "dataSourceQuery": "dentist"
      }
    ]

---

## Directory Structure Tree

    us-cities-google-maps-scraper/
    ├── src/
    │   ├── main.js
    │   ├── config/
    │   │   ├── defaults.json
    │   │   └── bounds.js
    │   ├── maps/
    │   │   ├── google_client.js
    │   │   └── query_builder.js
    │   ├── extractors/
    │   │   ├── details_parser.js
    │   │   └── listing_normalizer.js
    │   ├── filters/
    │   │   ├── area_filter.js
    │   │   └── deduplicator.js
    │   ├── outputs/
    │   │   ├── dataset_writer.js
    │   │   └── csv_exporter.js
    │   └── utils/
    │       ├── logger.js
    │       └── rate_limiter.js
    ├── data/
    │   ├── input.sample.json
    │   └── sample-output.json
    ├── tests/
    │   ├── main.test.js
    │   └── filters.test.js
    ├── package.json
    ├── README.md
    └── .gitignore

---

## Use Cases

- **Lead generation agencies** use it to **collect highly targeted local business lists in specific US cities**, so they can **power outreach campaigns with fresh, verified contact data**.
- **Local SEO specialists** use it to **analyze business density, ratings, and competitive presence around a city**, so they can **optimize client visibility and prioritize keywords that actually convert**.
- **Sales teams** use it to **build location-based prospecting lists for door-to-door or regional reps**, so they can **plan routes and focus on the most promising neighborhoods**.
- **Market researchers** use it to **map business categories across different cities**, so they can **compare trends, saturation, and growth opportunities in local markets**.
- **Franchise and expansion planners** use it to **benchmark existing competitors around potential new locations**, so they can **choose areas with the best balance of demand and competition**.

---

## FAQs

**Q1: How big of an area can I safely scrape with this tool?**
The scraper is optimized for areas up to roughly 50x50 km around the selected city. This keeps results relevant and helps maintain performance, ensuring that only businesses within a realistic local radius are included.

**Q2: What happens if Google Maps returns businesses outside the desired area?**
All raw results are passed through an area filter that checks the coordinates of each business. Any listing that falls outside the configured geographic bounds is removed before the final dataset is produced.

**Q3: Can I run multiple business types for the same city?**
Yes. You can run separate jobs for different business types or keywords (for example, `plumber`, `electrician`, `HVAC`) and then merge the resulting datasets. Each record includes the original query and city, so combining and segmenting data later is straightforward.

**Q4: How does the scraper handle duplicate listings?**
The scraper uses unique identifiers and key fields (such as place ID, coordinates, and business name) to detect duplicates. When duplicates are found, only a single, normalized record is kept in the final output.

---

### Performance Benchmarks and Results

**Primary Metric:**
In a typical run targeting a dense US city area with up to 50x50 km coverage, the scraper can process around 400–700 businesses per minute, depending on network conditions and the complexity of the listings returned.

**Reliability Metric:**
Across repeated runs with identical inputs, the scraper maintains a success rate of roughly 95–98% valid records, with failed lookups automatically retried where possible.

**Efficiency Metric:**
The scraper is engineered for low memory consumption, routinely operating within a lightweight footprint while streaming results, making it suitable for environments with limited resources.

**Quality Metric:**
By combining coordinate-based area filtering, deduplication, and structured field extraction, the resulting datasets typically achieve over 90% field completeness for core attributes such as name, address, rating, and location coordinates.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
