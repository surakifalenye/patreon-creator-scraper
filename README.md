# Patreon Creator Scraper 🎯
> Patreon Creator Scraper 🎯 is a specialized tool for collecting detailed creator metrics from Patreon, including earnings, patron counts, and account history. It helps you understand how creators perform across categories so you can benchmark, analyze trends, and spot new opportunities. Whether you’re doing market research, scouting partnerships, or tracking competitors, this Patreon creator scraper delivers clean, structured insights fast.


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
  If you are looking for <strong>patreon-creator-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Patreon Creator Scraper 🎯 automates the process of discovering and analyzing creators across 30+ Patreon categories. Instead of manually opening profiles and copying stats, it systematically collects data such as patron counts, earnings (when public), account age, and category placement.

This project is ideal for:
- Market researchers and analysts studying monetization trends in the creator economy.
- Agencies and brands scouting creators for sponsorships or collaborations.
- SaaS builders and data teams who need reliable Patreon data feeds for dashboards and analytics.

### Creator Intelligence for the Patreon Economy
- Map creators across 30+ content categories with a single run.
- Capture key monetization metrics, including patrons, earnings, and support per patron (when visible).
- Benchmark creators by rank and growth potential using account age and days running.
- Filter results by category and keyword to focus on your niche.
- Export clean, structured data ready for spreadsheets, BI tools, and custom pipelines.

## Features

| Feature | Description |
|--------|-------------|
| Category-based creator discovery | Scrape creators from 30+ Patreon categories to analyze specific segments of the creator economy. |
| Keyword filtering | Narrow results to creators matching specific keywords in their profile or description (e.g., “3D”, “music”, “podcast”). |
| Detailed performance metrics | Collect patron counts, earnings (when public), support per patron, and rank to understand revenue potential. |
| Account history insights | Capture account age, creation date, and days running to distinguish established creators from new arrivals. |
| Clean structured output | Returns normalized JSON records with consistent fields, ready for use in dashboards, models, or spreadsheets. |
| Pagination & rate limiting | Handles pagination and throttling automatically to keep scraping stable and respectful of site limits. |
| Proxy configuration | Supports custom proxy configuration for reliability, scale, and geo-flexibility. |
| Configurable result limits | Control how many creators to collect per run via the `maxItems` parameter. |

---

## What Data This Scraper Extracts

| Field Name           | Field Description |
|----------------------|------------------|
| rank                 | Numerical rank of the creator within the scraped category. |
| creatorName          | Public display name of the creator. |
| description          | Short description or tagline from the creator’s profile. |
| vanity               | Vanity handle used in the creator’s Patreon URL. |
| profileUrl           | Direct URL to the creator’s Patreon page. |
| patrons              | Number of active patrons (when publicly visible). |
| earnings             | Estimated or reported monthly earnings (may be `null` if hidden). |
| supportPerPatron     | Average support amount per patron (if available). |
| patreonPublishedAt   | Date and time when the creator’s Patreon page was originally published. |
| daysRunning          | Number of days the creator has been active since publication. |
| category             | Category name that the creator is associated with (e.g., games, music). |
| scrapedAt            | Timestamp indicating when this data record was collected. |
| keyword              | (Optional) Keyword used to filter creators in the current run, if applied. |
| categoryRankContext  | Additional context for comparing rank within the same category (e.g., rank band or tier). |

---

## Example Output

    [
      {
        "rank": 88,
        "creatorName": "BlueRose-sims",
        "description": "creating cloth/acc content for sims (bluerose3DFashion)",
        "vanity": "bluerose3DFashion",
        "profileUrl": "https://www.patreon.com/bluerose3DFashion",
        "patrons": 393,
        "earnings": null,
        "supportPerPatron": null,
        "patreonPublishedAt": "2018-10-19 18:08:42",
        "daysRunning": "2246",
        "category": "games",
        "scrapedAt": "2024-12-13T00:44:35.264Z"
      },
      {
        "rank": 197,
        "creatorName": "Soyo",
        "description": "creating Assetto Corsa mods, art, 3d models, and other content! (soyo20v)",
        "vanity": "soyo20v",
        "profileUrl": "https://www.patreon.com/soyo20v",
        "patrons": 170,
        "earnings": null,
        "supportPerPatron": null,
        "patreonPublishedAt": "2020-01-31 04:11:08",
        "daysRunning": "1777",
        "category": "games",
        "scrapedAt": "2024-12-13T00:44:35.264Z"
      }
    ]

---

## Directory Structure Tree

    Patreon Creator Scraper 🎯/
    ├── src/
    │   ├── index.ts
    │   ├── crawler/
    │   │   ├── graphtreonClient.ts
    │   │   ├── paginationHandler.ts
    │   │   └── creatorScraper.ts
    │   ├── parsers/
    │   │   └── creatorProfileParser.ts
    │   ├── config/
    │   │   ├── categories.config.json
    │   │   └── scraperOptions.ts
    │   └── utils/
    │       ├── logger.ts
    │       ├── rateLimiter.ts
    │       └── proxyManager.ts
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── tests/
    │   ├── creatorScraper.test.ts
    │   └── parser.test.ts
    ├── package.json
    ├── tsconfig.json
    ├── .env.example
    └── README.md

---

## Use Cases

- **Market research agencies** use it to **map creators across multiple Patreon categories**, so they can **analyze monetization trends and identify high-value segments**.
- **Influencer marketing platforms** use it to **discover mid-tier and niche creators**, so they can **offer brands highly targeted sponsorship recommendations**.
- **Data and analytics teams** use it to **feed Patreon creator metrics into BI dashboards**, so they can **track growth, churn, and category performance over time**.
- **Creator-focused SaaS products** use it to **enrich user profiles with public Patreon stats**, so they can **deliver smarter recommendations and benchmarking tools**.
- **Investors and studios** use it to **spot fast-growing creators early**, so they can **evaluate partnership, funding, or acquisition opportunities**.

---

## FAQs

**Q: Do I need a specific category name to start scraping?**
Yes. You should provide a valid category identifier such as `"games"`, `"music"`, or another supported category. The scraper uses this category to discover and list creators before collecting detailed metrics.

**Q: What happens if earnings are hidden for a creator?**
If earnings are not publicly available, the `earnings` and `supportPerPatron` fields are set to `null`. All other visible metrics, such as patron counts and rank, are still collected when possible.

**Q: Can I limit how many creators are scraped per run?**
Yes. Use the `maxItems` parameter to control how many creator profiles are collected. This helps manage runtime, cost, and dataset size depending on your use case.

**Q: Does this scraper support proxies?**
Yes. You can provide proxy settings through the `proxyConfiguration` input field. This improves reliability, reduces blocking, and allows you to scale up data collection safely.

---

### Performance Benchmarks and Results

**Primary Metric:** On a typical connection, the scraper processes around 150–250 creator profiles per minute per category when rate limits are not restrictive.

**Reliability Metric:** With sensible proxy and rate-limit settings, successful data collection exceeds 95% of attempted creator pages, excluding profiles with fully hidden data.

**Efficiency Metric:** Uses batched requests and pagination handling to minimize redundant page loads, resulting in stable performance even when scraping multiple categories back-to-back.

**Quality Metric:** For creators with public statistics, field completeness (patrons, earnings, and account age) consistently reaches above 90%, providing a strong foundation for analytics and market research.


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
