# Front Knowledge Base Scraper
> A fast and efficient tool for extracting categories and articles from any public Front knowledge base. It helps teams collect structured help center content for analysis, migration, or documentation workflows with minimal setup.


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
  If you are looking for <strong>front-knowledge-base</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured content from public Front knowledge bases, including categories and articles, in a clean and predictable format. It solves the challenge of manually copying or auditing help center content by automating data collection. The tool is ideal for product teams, support managers, and developers working with Front-based documentation.

### Knowledge Base Content Extraction
- Works with any publicly accessible Front knowledge base
- Supports category-level and article-level data collection
- Designed for speed and low operational cost
- Simple configuration with flexible crawling limits

## Features
| Feature | Description |
|----------|-------------|
| Category Listing | Retrieves all top-level knowledge base categories. |
| Article Listing | Extracts article metadata and content from categories. |
| Full Article Export | Collects all available articles in a single run. |
| Configurable Crawling | Control limits and behavior through crawler options. |
| Proxy Compatibility | Designed to work reliably with proxy-enabled requests. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| category_id | Unique identifier of the knowledge base category. |
| category_name | Display name of the category. |
| article_id | Unique identifier of the article. |
| article_title | Title of the help center article. |
| article_url | Public URL of the article. |
| article_content | Main textual content of the article. |
| last_updated | Last modification timestamp of the article. |

---
## Directory Structure Tree

    Front Knowledge Base/
    ├── src/
    │   ├── index.js
    │   ├── crawler/
    │   │   ├── categoryCrawler.js
    │   │   └── articleCrawler.js
    │   ├── parsers/
    │   │   ├── categoryParser.js
    │   │   └── articleParser.js
    │   └── config/
    │       └── crawler.config.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Support teams** use it to audit help center content, so they can identify outdated or missing articles.
- **Product managers** use it to export documentation, so they can migrate knowledge bases between platforms.
- **Developers** use it to index articles, so they can integrate help content into internal tools.
- **Content strategists** use it to analyze article coverage, so they can improve documentation quality.

---
## FAQs
**Does this tool support sub-categories?**
Currently, only top-level categories are supported. Articles must exist directly under their parent category to be extracted correctly.

**What happens if the article limit is too low?**
If the maximum request limit is lower than the total number of articles, the extraction may return no results. Setting the limit to unlimited avoids this issue.

**How can I verify the knowledge base URL is valid?**
If the knowledge base does not exist or is not public, requests may fail due to unsupported content types.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of articles per minute on medium-sized knowledge bases.

**Reliability Metric:** Maintains a high success rate when crawler limits are correctly configured.

**Efficiency Metric:** Optimized request handling minimizes redundant page loads.

**Quality Metric:** Extracted articles retain full textual content with consistent field structure.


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
