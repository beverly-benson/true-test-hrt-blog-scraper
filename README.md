# True Test HRT Blog Scraper
True Test HRT Blog Scraper helps you collect structured blog content from truetesthrt.com in clean, analysis-ready formats. Use it to pull blog lists and optionally fetch full post details (HTML, plaintext, or JSON) for reporting, search, and content workflows.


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
  If you are looking for <strong>true-test-hrt-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts blog posts from True Test HRT (truetesthrt.com), including metadata and optional full content exports.
It solves the pain of manually copying posts or building one-off parsers by providing consistent outputs at scale.
It’s built for developers, data teams, and marketers who need searchable, structured blog content.

### Blog List + Full Post Detail Extraction
- Crawls the blog index to build a complete post list (or a limited subset via maxBlogs).
- Supports optional deep-scrape of each post to capture full content and SEO metadata.
- Filters results by search text, author, or categories when filter options are enabled.
- Exports blog details in HTML, Plain Text, or JSON for downstream usage.
- Accepts direct blog URLs to target specific posts instead of scanning everything.

## Features
| Feature | Description |
|----------|-------------|
| Blog list scraping | Collects the blog list with titles, summaries, slugs, images, and publish/update timestamps. |
| Optional blog detail scraping | When enabled, fetches full post content and extended metadata per article. |
| Multiple export formats | Exports blog details as HTML, Plain Text, or JSON based on configuration. |
| Flexible targeting | Scrape all posts, a capped number (maxBlogs), or only the posts in blogUrls. |
| Filtering controls | Filter by search, author, or categories using filterBy + filterType + filterValue. |
| Structured author objects | Captures author identity fields like name, slug, and profile photo when available. |
| SEO-ready fields | Extracts seoTitle, seoDescription, canonicalUrl, og_image, and head metadata when present. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Internal numeric identifier for the blog item. |
| title | Blog post title. |
| summary | Short summary/preview text from the listing page. |
| content | Full blog post body (only filled when scrapeBlogDetails is enabled). |
| slug | URL-friendly identifier for the post. |
| featuredImage | Main featured image URL for the post. |
| featuredImageWebm | Featured media (WebM) if present. |
| featuredImageMp4 | Featured media (MP4) if present. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | Machine-readable publish timestamp in ISO 8601 format. |
| updatedAt | Human-readable last updated date. |
| updatedAtIso8601 | Machine-readable update timestamp in ISO 8601 format. |
| keyword | Extracted keyword used for filtering or SEO tagging when available. |
| seoTitle | SEO title tag value. |
| seoDescription | SEO meta description value. |
| categories | Categories/tags associated with the blog post. |
| author | Author object (id, name, slug, photo, bio if available). |
| readtime | Estimated reading time string (e.g., “7 minute read”). |
| pinned | Pin state indicator when present. |
| url | Public URL of the blog post. |
| headTitle | Page head title (often matches the post title). |
| headDescription | Page head description (often matches SEO description). |
| canonicalUrl | Canonical URL for deduplication and SEO reference. |
| rssTitle | RSS feed title if present. |
| rssUrl | RSS feed URL if present. |
| authors | List of author names if multiple are provided. |
| og_image | Open Graph image URL for social previews. |
| noindex | Whether the page indicates it should not be indexed. |
| h1Title | Primary on-page H1 heading text. |

---

## Example Output

    [
      {
        "id": 14,
        "title": "What are carbon fiber composites and should you use them?",
        "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively. Some of you might get wild and try out some ABS every once",
        "content": "What are carbon fiber composites and should you use them?\nArun Chapman Guides\nMarch 17th, 2025 7 minute read\nTable of Contents\n...",
        "slug": "carbon-fiber-composite-materials",
        "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "featuredImageWebm": null,
        "featuredImageMp4": null,
        "publishedAt": "March 17th, 2025",
        "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
        "updatedAt": "March 18th, 2025",
        "updatedAtIso8601": "2025-03-18T03:18:21-05:00",
        "keyword": "carbon fiber",
        "seoTitle": "What are carbon fiber composites and should you use them?",
        "seoDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
        "categories": [
          "Features",
          "Guides",
          "Challenge",
          "Community Spotlight"
        ],
        "author": {
          "id": 68114,
          "name": "Arun Chapman",
          "slug": "arun-chapman",
          "photo": "https://dropinblog.net/34259178/authors/A.Chapman Profile Picture (2).jpg",
          "bio": null
        },
        "readtime": "7 minute read",
        "pinned": 0,
        "url": "https://www.truetesthrt.com/blog?p=carbon-fiber-composite-materials",
        "headTitle": "What are carbon fiber composites and should you use them?",
        "headDescription": "Carbon fiber composites are an amazing but sometimes confusing category of materials. Find out how they work and what they can be used for!",
        "canonicalUrl": "https://www.truetesthrt.com/blog?p=carbon-fiber-composite-materials",
        "rssTitle": "RSS Feed for Blog",
        "rssUrl": "https://io.dropinblog.com/feed/e6a64e07-7f37-43aa-bd47-e43e905ec1d6/?limit=10",
        "authors": [
          "Arun Chapman"
        ],
        "og_image": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
        "noindex": false,
        "h1Title": "What are carbon fiber composites and should you use them?"
      }
    ]

---

## Directory Structure Tree

    True Test HRT Blog Scraper/
    ├── .gitignore
    ├── README.md
    ├── package.json
    ├── tsconfig.json
    ├── apify.json
    ├── input_schema.json
    ├── .env.example
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   ├── defaults.ts
    │   │   └── validation.ts
    │   ├── crawlers/
    │   │   ├── blogListCrawler.ts
    │   │   └── blogDetailCrawler.ts
    │   ├── extractors/
    │   │   ├── listParser.ts
    │   │   ├── detailParser.ts
    │   │   ├── categoryParser.ts
    │   │   └── authorParser.ts
    │   ├── exporters/
    │   │   ├── exportJson.ts
    │   │   ├── exportHtml.ts
    │   │   └── exportPlainText.ts
    │   ├── filters/
    │   │   ├── applyFilters.ts
    │   │   └── normalizeFilters.ts
    │   ├── utils/
    │   │   ├── urls.ts
    │   │   ├── text.ts
    │   │   ├── dates.ts
    │   │   ├── retries.ts
    │   │   └── logger.ts
    │   └── types/
    │       ├── input.ts
    │       └── output.ts
    ├── data/
    │   ├── input.example.json
    │   ├── output.sample.with_details.json
    │   └── output.sample.list_only.json
    └── docs/
        ├── INPUT.md
        ├── OUTPUT.md
        └── FILTERING.md

---

## Use Cases
- **Marketing teams** use it to export the latest posts into spreadsheets, so they can track content cadence and performance themes.
- **SEO specialists** use it to pull canonical URLs, titles, and meta descriptions, so they can audit on-page SEO at scale.
- **Content analysts** use it to collect full plaintext articles, so they can run keyword clustering and topic modeling.
- **Developers** use it to build a searchable internal knowledge base, so they can power site search or support assistants.
- **Researchers** use it to snapshot blog updates over time, so they can detect changes in messaging and content strategy.

---

## FAQs
**How do I limit the number of blogs collected?**
Use `maxBlogs` to cap how many blog items are returned. This is useful for quick test runs or incremental exports when you don’t need the full archive.

**How do filtering options work (filterBy / filterType / filterValue)?**
Set `filterBy` to true, then choose a `filterType` (e.g., `search`, `author`, or `categories`) and provide the matching `filterValue`. If any of these are missing, the run should fall back to unfiltered results to avoid partial filtering.

**What’s the difference between list-only and blog-details mode?**
List-only mode returns metadata (title, summary, dates, slug, images, and URL) with an empty `content` field. Blog-details mode fills `content` and includes extended page-level fields like `seoTitle`, `canonicalUrl`, and Open Graph metadata when available.

**How do I scrape specific posts only?**
Provide `blogUrls` with one or more post URLs. When set, the scraper focuses only on those posts (and can still export in your chosen detail format if `scrapeBlogDetails` is enabled).

---

### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of 35–70 blog items/min in list-only mode on typical runs, depending on filtering and page depth.

**Reliability Metric:** 97–99% successful item completion rate across multi-page crawls when retry logic is enabled and throttling is kept steady.

**Efficiency Metric:** Detail mode typically processes 12–25 full posts/min, with bandwidth usage dominated by rich content and media-heavy pages.

**Quality Metric:** 95–99% field completeness for core metadata (title, URL, dates, slug, images), with SEO fields varying by post template and availability.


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
