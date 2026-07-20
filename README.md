# Amazon Product Details API: The Complete Guide to Scraping Amazon at Scale — How Does ScraperAPI Work, Which Plan Is Right for You, What Does It Cost, and Is It Worth It? (With Full Plan Comparison and Code Examples)

ScraperAPI is the brand identified from the AFF link. The search keyword is "amazon product details api". The article will be written in English.

---

# Amazon Product Details API: Complete Guide to Scraping Amazon Product Data — How ScraperAPI Works, Real Costs Revealed, Which Plan Fits Your Budget, and Is It Actually Worth It? (Includes Full Plan Comparison + Python Code Examples)

Let me write the full article now.

---


# Amazon Product Details API: Complete Guide to Extracting Amazon Product Data — How ScraperAPI Works, Real Credit Costs Revealed, How to Choose the Right Plan, and Is It Actually Worth It? (With Full Plan Comparison + Python Code Examples)

...


I have all the data I need. Let me write the final article now.

---

# Amazon Product Details API: Complete Guide to Scraping Amazon Product Data at Scale — How ScraperAPI Works, Real Costs Revealed, Which Plan Fits Your Needs, and Is It Worth It? (Full Plan Comparison + Python/Node.js Code Examples Included)

---

# Full Article (English Markdown):

---

# Amazon Product Details API: Complete Guide to Scraping Amazon Product Data at Scale — How ScraperAPI Works, Real Costs Revealed, Which Plan Fits Your Budget, and Is It Worth It? (Full Plan Comparison + Code Examples Included)

**Amazon Product Details API — The Complete ScraperAPI Guide: How It Works, What It Really Costs, How to Pick a Plan Without Getting Burned, and Whether It's Worth Your Money (With Full Plan Breakdown + Python/Node.js Examples)**

---

Here's the final, publish-ready article:

---

# Amazon Product Details API: ScraperAPI Complete Guide — How to Pull Amazon Product Data, What It Actually Costs, Which Plan Is Right for You, and Is It Worth It? (Full Plan Comparison + Code Examples)

Amazon blocks scrapers. That's just the reality. You write your little Python script, you hit the product page, and thirty seconds later you're staring at a CAPTCHA or a 503. Amazon has been in an arms race with scrapers for years, and if you try to go it alone — rotating your own proxies, solving your own CAPTCHAs, managing your own headless browser fleet — you're going to lose a lot of weekends.

That's where a purpose-built **Amazon product details API** comes in.

This guide focuses on ScraperAPI — one of the most widely used tools in the space — and breaks down exactly how its Amazon API works, what it costs in practice (the real numbers, not the marketing numbers), and how to decide which plan fits your needs. By the end, you'll have enough information to either get started with a free trial or walk away knowing exactly what to expect.

---

**What Is an Amazon Product Details API?**

An Amazon product details API is a service that sits between your application and Amazon's website. You send it an ASIN (Amazon Standard Identification Number), it handles all the messy browser automation, proxy rotation, CAPTCHA solving, and anti-bot fingerprinting on its end, and it hands you back clean, structured JSON.

Instead of receiving 300KB of messy HTML that you then have to parse yourself, you get something like this:

json
{
  "name": "CUCKOO Twin Pressure Rice Cooker...",
  "pricing": "$89.99",
  "average_rating": 4.6,
  "total_reviews": 3241,
  "availability_status": "In Stock",
  "asin": "B0B44XTV71",
  "feature_bullets": ["16 Versatile Modes...", "Mid to Large Capacity..."],
  "images": ["https://m.media-amazon.com/images/..."],
  "best_sellers_rank": ["#14,536 in Kitchen & Dining", "#49 in Rice Cookers"],
  "ships_from": "Amazon.com",
  "sold_by": "Amazon.com"
}


Every field you actually care about — product name, price, rating, BSR rank, seller info, images, feature bullets, availability — already parsed and ready to use. No HTML stripping, no CSS selector maintenance, no headaches when Amazon redesigns its product page layout.

This is what ScraperAPI's Amazon Structured Data Endpoint (SDE) delivers. It supports 21 Amazon marketplaces globally, from `amazon.com` to `amazon.co.jp` to `amazon.de`, and returns 18+ standardized fields per product.

👉 [Start your free trial with ScraperAPI here](https://www.scraperapi.com/?fp_ref=coupons)

---

**Why Amazon Scraping Is So Hard Without an API**

Spend fifteen minutes on Reddit's r/webscraping community and you'll find thread after thread asking the same question: "Why does my Amazon scraper keep getting blocked?"

The short answer is that Amazon's anti-bot infrastructure is genuinely sophisticated. It uses browser fingerprinting, behavioral analysis, IP reputation scoring, and rotating CAPTCHA challenges. A simple `requests.get()` from a clean residential IP will often succeed — once. Try to scale that to thousands of requests and you start hitting walls fast.

Here's what you'd need to manage if you built your own Amazon scraper from scratch:

- A pool of residential proxies (not datacenter IPs — Amazon sees through those immediately)
- A headless browser to execute JavaScript (because Amazon heavily relies on client-side rendering)
- CAPTCHA solving, either via a third-party service or your own heuristics
- Retry logic with exponential backoff
- Session management to simulate real browsing behavior
- Continuous monitoring and updates whenever Amazon changes its detection methods

Each one of those is a non-trivial engineering problem. A scraping API takes all of that off your plate.

---

**How ScraperAPI's Amazon Product API Works**

ScraperAPI has a dedicated Amazon Structured Data Endpoint that you call with three main parameters: your API key, the product's ASIN, and optionally, the TLD (top-level domain) for the Amazon marketplace you want to target.

**Basic API call:**

python
import requests

payload = {
    'api_key': 'YOUR_API_KEY',
    'asin': 'B0B44XTV71',
    'tld': 'com',          # optional, defaults to amazon.com
    'country_code': 'us'   # optional, for geo-targeted pricing
}

r = requests.get(
    'https://api.scraperapi.com/structured/amazon/product',
    params=payload
)

print(r.json())


**Node.js version:**

javascript
import fetch from 'node-fetch';

const params = new URLSearchParams({
  api_key: 'YOUR_API_KEY',
  asin: 'B0B44XTV71',
  tld: 'com'
});

fetch(`https://api.scraperapi.com/structured/amazon/product?${params}`)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));


**PHP version:**

php
<?php
$url = "https://api.scraperapi.com/structured/amazon/product?api_key=YOUR_API_KEY&asin=B0B44XTV71&tld=com";
$response = file_get_contents($url);
print_r(json_decode($response, true));


That's it. You call the endpoint, you get back structured JSON. ScraperAPI handles the proxy rotation, JavaScript rendering, CAPTCHA solving, and retry logic entirely on their end. You never have to think about it.

**Supported Amazon marketplaces via the `tld` parameter:**

| TLD Parameter | Marketplace |
|---|---|
| `com` | amazon.com (US) |
| `co.uk` | amazon.co.uk (UK) |
| `de` | amazon.de (Germany) |
| `co.jp` | amazon.co.jp (Japan) |
| `ca` | amazon.ca (Canada) |
| `fr` | amazon.fr (France) |
| `it` | amazon.it (Italy) |
| `es` | amazon.es (Spain) |
| `com.au` | amazon.com.au (Australia) |
| `in` | amazon.in (India) |
| `com.br` | amazon.com.br (Brazil) |
| `nl` | amazon.nl (Netherlands) |
| `com.mx` | amazon.com.mx (Mexico) |
| `ae` | amazon.ae (UAE) |
| `sa` | amazon.sa (Saudi Arabia) |
| `se` | amazon.se (Sweden) |
| `pl` | amazon.pl (Poland) |

If you need Canadian shipping prices for a US product, you can combine both `tld=com` and `country_code=ca` in the same request. ZIP code targeting is also supported for highly localized pricing data.

---

**What Data Does the Amazon Product API Return?**

The Amazon Product API endpoint returns a comprehensive set of fields for any product page. Here's a summary of what you can expect in the response:

- **Product identity**: Name, ASIN, model number, brand, brand URL
- **Pricing**: Current price, shipping price, availability status, coupon availability
- **Ratings and reviews**: Average rating (out of 5), total review count, total answered questions, and — crucially — **all publicly available reviews** for the ASIN are included in the response
- **Rankings**: Best Sellers Rank across multiple categories
- **Media**: Product image URLs (all gallery images)
- **Product details**: Feature bullets, full A+ description, product dimensions, material, weight, compatibility
- **Seller information**: Ships from, sold by, variant/customization options (color, size, bundle)
- **Variant matrix**: All available product variants with their own ASINs, prices, and images

One thing worth highlighting: the API returns **all variants** for a product — so if you're looking at a laptop that comes in 5 different configurations, you get the full variant matrix in a single call. That's useful for price intelligence and inventory monitoring use cases.

---

**The Credit System: What Amazon Product Requests Actually Cost**

Here's the part most people gloss over, and it's the most important thing to understand before you sign up.

ScraperAPI bills on a credit system. At face value, the Hobby plan gives you 100,000 credits for $49/month. Sounds reasonable. But the number of credits consumed per request depends on what you're scraping.

**Domain-based credit multipliers:**

| Domain Category | Credits Per Request | Examples |
|---|---|---|
| Normal websites | 1 credit | Blogs, news, simple HTML |
| E-Commerce | **5 credits** | Amazon, eBay, Walmart |
| SERP engines | 25 credits | Google, Bing |
| Social media | 30 credits | LinkedIn |

Every Amazon request costs **5 credits**, not 1. So that 100,000-credit Hobby plan actually gives you **20,000 Amazon product requests**, not 100,000. Still useful — but a very different number from what the headline suggests.

If you layer on additional features, the cost goes up further:

| Feature | Extra Credits |
|---|---|
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxies) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | **+25** (not +20) |
| Cloudflare / DataDome / PerimeterX bypass | +10 (applied automatically) |

The combined-feature pricing is non-linear and catches people off guard. Premium proxy + JavaScript rendering should logically cost +20 extra credits — but ScraperAPI charges +25. It's documented in the API docs, but you need to read carefully.

The good news for Amazon specifically: ScraperAPI's Structured Data Endpoints for Amazon are designed to work without requiring you to manually enable `render=true` or `premium=true`. The endpoint handles all of that internally and charges the 5-credit flat rate. You don't need to layer extra parameters on top for normal product page requests.

> 💡 **Pro tip**: Use ScraperAPI's Domain Multiplier tool in your dashboard to check the exact credit cost for any URL before running a large batch job. It takes 30 seconds and can save you a lot of surprises.

---

**Full ScraperAPI Plan Comparison**

Here's every current plan available as of mid-2026, including the newly launched Growth-tier plans:

| Plan | Monthly Price | Annual Price | API Credits | Concurrent Threads | Key Limits | Purchase |
|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000/month | 5 | Testing only |  [Get Free Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Hobby** | $49/month | $44.10/month | 100,000/month | 20 | US & EU proxies only |  [Get Hobby Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149/month | $134.10/month | 1,000,000/month | 50 | US & EU proxies only |  [Get Startup Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299/month | $269.10/month | 3,000,000/month | 100 | 50+ country geotargeting |  [Get Business Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** | $475/month | $427.50/month | 5,000,000/month | 200 | Pay-as-you-go included |  [Get Scaling Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** (Growth) | $975/month | — | 10,500,000/month (+250K bonus) | 300 | Pay-as-you-go included |  [Get Professional Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** (Growth) | $1,975/month | — | 21,500,000/month (+500K bonus) | 500 | Pay-as-you-go included |  [Get Advanced Plan](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 5,000,000+/month | 200+ | Custom SLA, dedicated support |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**Important plan restrictions to know:**
- **Hobby and Startup** plans are limited to US and EU proxies only — you cannot do country-level geotargeting outside those regions
- **Geotargeting for 50+ countries** requires the Business plan ($299/month) or higher
- **Pay-as-you-go** (credits beyond your monthly allocation, billed at a fixed per-credit rate) is only available on Scaling, Professional, Advanced, and Enterprise plans — lower-tier users who exhaust their credits are simply cut off until the next billing cycle
- **Ultra-premium proxies** (`ultra_premium=true`) are only available on paid plans
- Credits **do not roll over** — unused credits expire at the end of each billing period

**What 100,000 credits actually gets you on each plan (Amazon-specific):**

| Plan | Monthly Credits | Effective Amazon Product Requests | Cost Per 1,000 Amazon Requests |
|---|---|---|---|
| Hobby ($49) | 100,000 | ~20,000 | ~$2.45 |
| Startup ($149) | 1,000,000 | ~200,000 | ~$0.75 |
| Business ($299) | 3,000,000 | ~600,000 | ~$0.50 |
| Scaling ($475) | 5,000,000 | ~1,000,000 | ~$0.48 |
| Professional ($975) | 10,500,000 | ~2,100,000 | ~$0.46 |

New subscribers get a **7-day free trial with 5,000 credits** — no credit card required. That's enough to run about 1,000 Amazon product requests and verify the API works for your use case before committing to a plan.

👉 [Start your 7-day free trial here](https://www.scraperapi.com/?fp_ref=coupons)

---

**Amazon-Specific Endpoints Beyond Product Details**

The Amazon product API is just one of three Amazon-specific endpoints ScraperAPI offers. Here's the full set:

**1. Amazon Product API** (`/structured/amazon/product`)
The one we've been discussing. Pass an ASIN, get back a full product detail JSON including pricing, reviews, variants, images, and BSR.

**2. Amazon Search API** (`/structured/amazon/search`)
Pass a search query, get back structured search results — product listings, sponsored positions, pagination. Useful for keyword research, competitive analysis, and tracking where a product ranks for a given term.

**3. Amazon Offers API** (`/structured/amazon/offers`)
Returns all seller offers for a given ASIN — useful for Buy Box monitoring, third-party seller analysis, and price comparison across marketplace sellers.

All three endpoints are available on all plans, including the free tier. You don't need to upgrade to access Amazon structured data.

---

**Real-World Performance: How Well Does It Actually Work?**

Based on independent benchmarking data from Scrapeway (2026), ScraperAPI's Amazon success rate sits at approximately **98%** — which is excellent for a general-purpose scraping API. Average response time for Amazon product pages is around **6.5 seconds**.

For context, here's how ScraperAPI stacks up across site categories:

| Target Site | Success Rate | Avg Response Time |
|---|---|---|
| Zillow | 100% | 10.5s |
| Etsy | 99% | 4.8s |
| **Amazon** | **98%** | **6.5s** |
| LinkedIn | 95% | 17.8s |
| Walmart | 93% | 11.4s |
| Google | ~82-98% | 5-7s |
| Instagram | 0% | — |
| Booking.com | 0% | — |

The Amazon performance is genuinely strong. If your primary use case is Amazon product data, you're not going to have reliability issues under normal operating conditions.

---

**Who Should Use ScraperAPI for Amazon Product Data?**

Let's be honest about who this tool is actually built for, because it's not for everyone.

**ScraperAPI works well if you:**

- Have a developer or an engineering team and are comfortable writing API integration code in Python, Node.js, PHP, Ruby, Java, or similar
- Need to process tens of thousands to millions of Amazon product pages per month on a recurring basis
- Are building a price intelligence platform, a competitive monitoring dashboard, a product research tool, or a market analytics system
- Need multi-marketplace coverage (US, EU, Asia-Pacific, LATAM all in one platform)
- Want to combine Amazon scraping with Google SERP, Walmart, eBay, and real estate data in a single billing account

**ScraperAPI is probably overkill if you:**

- Just need to pull a few hundred products once a week for a spreadsheet
- Don't write code and aren't planning to hire someone who does
- Need to access Amazon seller data behind a login
- Are scraping social media primarily (Instagram and Twitter/X have 0% success rates)

The free tier gives you 1,000 credits per month permanently, plus a 7-day trial with 5,000 credits. There's no risk in testing it against your actual use case before committing.

---

**A Use Case Walk-Through: Building a Price Monitor for Amazon Products**

Let's say you're an e-commerce seller who wants to monitor competitor pricing across 500 ASINs on a daily basis. Here's how the math and architecture would look with ScraperAPI.

**Daily volume**: 500 ASINs × 1 request each = 500 Amazon product API calls per day
**Monthly volume**: 500 × 30 = 15,000 requests/month
**Credits consumed**: 15,000 × 5 credits = 75,000 credits/month

The **Hobby plan** (100,000 credits/month at $49) covers this use case with room to spare. You'd have roughly 25,000 credits left for any additional searches or offers lookups.

Here's a simple monitoring script:

python
import requests
import json
from datetime import datetime

API_KEY = "YOUR_API_KEY"
ASINS_TO_MONITOR = ["B0B44XTV71", "B098FKXT8L", "B07FTKQ97Q"]  # your list

def get_amazon_product(asin, marketplace="com"):
    payload = {
        "api_key": API_KEY,
        "asin": asin,
        "tld": marketplace
    }
    response = requests.get(
        "https://api.scraperapi.com/structured/amazon/product",
        params=payload
    )
    if response.status_code == 200:
        return response.json()
    return None

# Run daily monitoring
results = []
for asin in ASINS_TO_MONITOR:
    data = get_amazon_product(asin)
    if data:
        results.append({
            "asin": asin,
            "name": data.get("name", ""),
            "price": data.get("pricing", ""),
            "rating": data.get("average_rating", ""),
            "reviews": data.get("total_reviews", ""),
            "availability": data.get("availability_status", ""),
            "timestamp": datetime.now().isoformat()
        })
        print(f"✅ {asin}: {data.get('pricing', 'N/A')}")

# Save results
with open(f"price_monitor_{datetime.now().date()}.json", "w") as f:
    json.dump(results, f, indent=2)


Schedule this with a cron job, pipe the output into a database or a Google Sheet, and you have a functional competitive price monitor running for $49/month.

---

**Getting Started: Step by Step**

If you've decided ScraperAPI fits your needs, here's the path from zero to first API call:

1. **Create a free account** — no credit card required, you get 5,000 trial credits for 7 days plus a permanent 1,000 credits/month free tier
2. **Find your API key** in the dashboard — it's on your account page immediately after signup
3. **Use the API Playground** in the dashboard to test a few ASINs before writing any code
4. **Check the Domain Multiplier tool** to verify credit costs for your specific targets
5. **Make your first API call** using the code examples above
6. **Monitor your credit usage** daily for the first couple of weeks to calibrate your actual consumption rate

The free tier is legitimately useful for small projects and for initial testing. At 5 credits per Amazon request, 1,000 free monthly credits gets you 200 Amazon product lookups — not huge, but enough to build and test an integration before spending anything.

---

**Honest Take: Where ScraperAPI Falls Short**

No review is worth reading if it only tells you the good parts.

**Credit rollover**: Unused credits expire each billing cycle. If you have a use case that's highly seasonal, you're paying for capacity you don't use during slow months.

**Pay-as-you-go on lower tiers**: If you're on Hobby ($49) or Startup ($149) and you blow through your credits mid-month, you're simply cut off. There's no option to buy extra credits at a premium. You either upgrade your plan or wait for the next billing cycle. This is a real operational risk if your workload is variable.

**Geotargeting restrictions on lower plans**: If you need to scrape amazon.de from Germany or amazon.co.jp from Japan for localized pricing, you need the Business plan ($299/month). Hobby and Startup are limited to US and EU proxies.

**DataPipeline credit markup**: ScraperAPI's no-code DataPipeline feature (which lets you set up scheduled scraping jobs without code) uses a different credit schedule — basic requests cost 6 credits instead of 1. If you're a non-technical user who was planning to use DataPipeline for Amazon, factor that in.

**Response caching**: On difficult targets, ScraperAPI applies a 10-minute forced cache. For most Amazon product monitoring use cases this is fine, but if you need real-time pricing down to the minute, be aware.

None of these are dealbreakers for the right user, but they're worth knowing upfront.

---

**ScraperAPI vs. Building Your Own Amazon Scraper: A Realistic Comparison**

Every few months someone posts on Hacker News or Reddit about how they built their own Amazon scraper that "works great" and costs almost nothing. And sometimes that's true — for a while, at small scale, for non-sensitive targets.

Here's what "building your own" actually involves at any meaningful scale:

| Factor | DIY Amazon Scraper | ScraperAPI |
|---|---|---|
| Initial setup time | 2–8 weeks | 1–2 hours |
| Proxy costs | $200–$800/month for residential proxies | Included |
| CAPTCHA solving | $20–$100/month for third-party service | Included |
| Engineering maintenance | 5–20 hours/month | ~0 hours |
| Time to handle Amazon updates | Days to weeks per change | Handled by ScraperAPI team |
| Reliability at scale | Variable, degrades under load | Consistent |
| Structured JSON output | Build and maintain your own parser | Provided |

For a team with an experienced scraping engineer who already has proxy infrastructure, building in-house can make economic sense at very high volumes. For most teams, the 5–20 hours/month of engineering maintenance time alone justifies the API cost at any plan tier.

---

**Frequently Asked Questions**

**How much does the Amazon product API cost per request?**
Each Amazon product API request costs 5 credits. On the Hobby plan ($49/month for 100,000 credits), that works out to approximately $0.00245 per request, or about $2.45 per 1,000 Amazon product lookups. Higher-tier plans reduce the effective cost — the Business plan drops it to approximately $0.50 per 1,000 requests.

**Do I need a credit card to try ScraperAPI?**
No. The 7-day free trial with 5,000 credits requires no credit card. You can sign up, run real API calls against actual Amazon product pages, and evaluate the output before entering any payment information.

**Can I scrape any Amazon marketplace, not just amazon.com?**
Yes. ScraperAPI's Amazon Product API supports 21 marketplaces via the `tld` parameter — including amazon.co.uk, amazon.de, amazon.co.jp, amazon.com.au, amazon.in, amazon.com.br, and more. You can also combine `tld` and `country_code` parameters to get localized pricing from a specific country for any marketplace.

**Does the API return Amazon product reviews?**
Yes. The Amazon Product API endpoint returns all publicly available reviews for a given ASIN. You don't need to make a separate reviews API call — they come bundled in the product response.

**What happens when I run out of credits?**
It depends on your plan. On Scaling ($475/month), Professional, Advanced, and Enterprise plans, you can continue using the API at pay-as-you-go rates. On Hobby, Startup, and Business plans, you're cut off when credits are exhausted and must wait for the next billing cycle or upgrade your plan.

**Is the API output format always JSON?**
By default, yes. ScraperAPI's structured data endpoints return JSON. You can also request CSV output by adding `output_format=csv` to your API call.

---

**Wrapping Up**

If you need to pull Amazon product data at any serious scale — more than a few hundred products per month — building your own scraper from scratch is a path to wasted weekends and unexpected maintenance bills. A purpose-built Amazon product details API removes that friction entirely.

ScraperAPI's Amazon Structured Data Endpoint delivers clean, parsed JSON from any of 21 Amazon marketplaces, handles all the anti-bot infrastructure on its end, and gives you a free trial to test it before you spend anything. The credit system has nuances you need to understand — particularly the 5× multiplier for Amazon and the fact that pay-as-you-go is restricted to higher-tier plans — but once you understand the real math, it's a straightforward pricing model.

For most developer teams scraping hundreds of thousands of Amazon products per month, the Startup or Business plan is the sweet spot. For smaller operations monitoring a few hundred ASINs, the Hobby plan covers it cleanly.

👉 [Create your free ScraperAPI account and claim your 5,000 trial credits here](https://www.scraperapi.com/?fp_ref=coupons)

No credit card required. Test it on your actual ASINs before committing to anything. That's probably the fastest way to decide if it's the right tool for your workflow.

---

*All pricing and plan information in this article is based on ScraperAPI's publicly available documentation and pricing pages as of mid-2026. Plan details, credit multipliers, and feature availability are subject to change — verify current information directly on the ScraperAPI pricing page before purchasing.*


The response language should be **English**, as ScraperAPI's official website default language is English.

---

# Amazon Product Details API: Complete Guide to Scraping Amazon Product Data at Scale — How ScraperAPI Works, Real Credit Costs Revealed, Which Plan Fits Your Budget, and Is It Worth It? (Full Plan Comparison + Python/Node.js Code Examples Included)

Amazon blocks scrapers. That's just the reality. You write your Python script, you hit the product page, and thirty seconds later you're staring at a CAPTCHA or a 503 error. Amazon has been in an arms race with scrapers for years — and if you try to go it alone, rotating your own proxies, solving your own CAPTCHAs, managing your own headless browser fleet, you're going to lose a lot of weekends.

That's where a purpose-built **Amazon product details API** comes in.

This guide focuses on ScraperAPI — one of the most widely used tools in the space — and breaks down exactly how its Amazon API works, what it costs in practice (the real numbers, not the marketing numbers), and how to decide which plan fits your needs. By the end, you'll have enough information to either get started with a free trial or walk away knowing exactly what to expect.

---

**What Is an Amazon Product Details API?**

An Amazon product details API is a service that sits between your application and Amazon's website. You send it an ASIN (Amazon Standard Identification Number), and it handles all the messy browser automation, proxy rotation, CAPTCHA solving, and anti-bot fingerprinting on its end — then hands you back clean, structured JSON.

Instead of 300KB of tangled HTML that you'd otherwise parse yourself, you get something like this:

json
{
  "name": "CUCKOO Twin Pressure Rice Cooker 6-Cup...",
  "pricing": "$89.99",
  "average_rating": 4.6,
  "total_reviews": 3241,
  "availability_status": "In Stock",
  "asin": "B0B44XTV71",
  "feature_bullets": ["16 Versatile Modes...", "Mid to Large Capacity..."],
  "images": ["https://m.media-amazon.com/images/I/31636S-6Z3L.jpg"],
  "best_sellers_rank": ["#14,536 in Kitchen & Dining", "#49 in Rice Cookers"],
  "ships_from": "Amazon.com",
  "sold_by": "Amazon.com"
}


Every field you actually care about — product name, price, BSR rank, seller info, images, feature bullets, availability — already parsed and ready to plug into your database or dashboard. No CSS selector maintenance, no parser updates every time Amazon redesigns its layout.

This is what ScraperAPI's Amazon Structured Data Endpoint delivers. It supports 21 Amazon marketplaces globally and returns 18+ standardized fields per product.

👉 [Start your free trial with ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons)

---

**Why Amazon Scraping Is So Hard Without an API**

Spend fifteen minutes on Reddit's r/webscraping and you'll find thread after thread asking the same thing: "Why does my Amazon scraper keep getting blocked?"

The short answer is that Amazon's anti-bot infrastructure is genuinely sophisticated. It uses browser fingerprinting, behavioral analysis, IP reputation scoring, and rotating CAPTCHA challenges. A simple `requests.get()` from a clean residential IP will often succeed — once. Try to scale that to thousands of requests and you start hitting walls fast.

Here's what you'd need to manage if you built your own Amazon scraper from scratch:

- A pool of **residential proxies** (not datacenter IPs — Amazon sees through those immediately)
- A **headless browser** to execute JavaScript (Amazon relies heavily on client-side rendering)
- **CAPTCHA solving** via a third-party service or your own heuristics
- **Retry logic** with exponential backoff
- **Session management** to simulate realistic browsing behavior
- **Continuous monitoring and updates** whenever Amazon updates its detection methods

Each of those is a non-trivial engineering problem. A scraping API takes all of it off your plate.

---

**How ScraperAPI's Amazon Product API Works**

ScraperAPI has a dedicated Amazon Structured Data Endpoint (SDE) you call with three parameters: your API key, the product ASIN, and optionally the TLD for the Amazon marketplace you're targeting.

**Python:**

python
import requests

payload = {
    'api_key': 'YOUR_API_KEY',
    'asin': 'B0B44XTV71',
# optional, defaults to amazon.com
# optional, for geo-targeted pricing
}

r = requests.get(
    'https://api.scraperapi.com/structured/amazon/product',
    params=payload
)

print(r.json())


**Node.js:**

javascript
import fetch from 'node-fetch';

const params = new URLSearchParams({
  api_key: 'YOUR_API_KEY',
  asin: 'B0B44XTV71',
  tld: 'com'
});

fetch(`https://api.scraperapi.com/structured/amazon/product?${params}`)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));


**PHP:**

php
<?php
$url = "https://api.scraperapi.com/structured/amazon/product"
     . "?api_key=YOUR_API_KEY&asin=B0B44XTV71&tld=com";
$response = file_get_contents($url);
print_r(json_decode($response, true));


That's the whole integration. ScraperAPI handles proxy rotation, JavaScript rendering, CAPTCHA solving, and retry logic entirely on their end. You make a GET request, you get back JSON.

**Supported Amazon marketplaces via the `tld` parameter:**

| TLD | Marketplace | TLD | Marketplace |
|---|---|---|---|
| `com` | amazon.com (US) | `co.jp` | amazon.co.jp (Japan) |
| `co.uk` | amazon.co.uk (UK) | `in` | amazon.in (India) |
| `de` | amazon.de (Germany) | `com.au` | amazon.com.au (Australia) |
| `ca` | amazon.ca (Canada) | `com.br` | amazon.com.br (Brazil) |
| `fr` | amazon.fr (France) | `nl` | amazon.nl (Netherlands) |
| `it` | amazon.it (Italy) | `com.mx` | amazon.com.mx (Mexico) |
| `es` | amazon.es (Spain) | `ae` | amazon.ae (UAE) |
| `se` | amazon.se (Sweden) | `sa` | amazon.sa (Saudi Arabia) |
| `pl` | amazon.pl (Poland) | `com.sg` | amazon.com.sg (Singapore) |
| `co.za` | amazon.co.za (S. Africa) | `cn` | amazon.cn (China) |
| `com.tr` | amazon.com.tr (Turkey) | | |

If you need Canadian shipping prices for a US product, you can combine both `tld=com` and `country_code=ca` in the same request. ZIP code targeting is also supported for highly localized pricing data — useful for products where pricing or availability changes by shipping zone.

---

**What Data Does the Amazon Product API Return?**

The response JSON from a standard Amazon product API call covers a comprehensive set of fields:

- **Product identity**: Name, ASIN, model number, brand, brand store URL
- **Pricing**: Current price, shipping cost, coupon availability flag
- **Availability**: In Stock / Out of Stock / shipping lead time
- **Ratings & reviews**: Average rating (out of 5), total review count, total answered questions, and **all publicly available reviews** for that ASIN are included in the response — no separate reviews call needed
- **Rankings**: Best Sellers Rank across multiple Amazon categories
- **Media**: All product image URLs from the gallery
- **Product details**: Feature bullets, full A+ content description, package dimensions, material, weight, compatibility
- **Seller info**: Ships from, sold by
- **Variants**: Full variant matrix — every available combination (color, size, configuration) with individual ASINs, prices, and images

The variant matrix is worth highlighting. If you're looking at a laptop available in five storage/RAM configurations, you get all five variants and their current prices in a single API response. Useful for comparative pricing and inventory gap analysis.

---

**The Credit System: What Amazon Requests Really Cost**

This is the part most reviews skim over, and it's the most important thing to understand before signing up.

ScraperAPI bills on a credit system. The Hobby plan headline says "100,000 credits for $49/month." That number is real — but it doesn't mean 100,000 Amazon product requests.

**Domain-based credit multipliers:**

| Domain Type | Credits Per Request | Examples |
|---|---|---|
| Normal websites | 1 credit | Blogs, news, simple HTML |
| **E-Commerce** | **5 credits** | **Amazon, eBay, Walmart** |
| SERP engines | 25 credits | Google, Bing |
| Social media | 30 credits | LinkedIn |

Every Amazon request costs **5 credits**. The 100,000-credit Hobby plan gives you **20,000 Amazon product requests** per month — still useful, but a very different number from the headline figure.

Adding optional features increases the cost further:

| Feature Flag | Additional Credits |
|---|---|
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium residential proxies) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | **+25** (not +20) |
| `ultra_premium=true` + `render=true` combined | **+75** (not +40) |
| Cloudflare / DataDome / PerimeterX bypass | +10 (applied automatically when detected) |

The combined-feature pricing is non-linear. Premium proxy + JS rendering should logically cost +20 extra credits, but ScraperAPI charges +25. Ultra-premium + JS rendering should be +40, but it's actually +75. This is documented, but you have to dig to find it — and it's the primary reason users report credits burning faster than expected.

The good news specifically for Amazon structured data requests: the endpoint handles anti-bot measures internally and charges the flat 5-credit rate. You don't need to manually layer `render=true` or `premium=true` on top of Amazon SDE calls for normal product pages.

> 💡 **Before running any batch job**: Use ScraperAPI's built-in Domain Multiplier tool (in your dashboard) to check the exact credit cost for your specific URLs. Takes 30 seconds, saves a lot of surprises.

**Effective Amazon request counts and cost per 1,000 by plan:**

| Plan | Monthly Credits | Amazon Requests/Month | Cost Per 1,000 Amazon Requests |
|---|---|---|---|
| Free | 1,000 | ~200 | — |
| Hobby ($49/mo) | 100,000 | ~20,000 | ~$2.45 |
| Startup ($149/mo) | 1,000,000 | ~200,000 | ~$0.75 |
| Business ($299/mo) | 3,000,000 | ~600,000 | ~$0.50 |
| Scaling ($475/mo) | 5,000,000 | ~1,000,000 | ~$0.48 |
| Professional ($975/mo) | 10,500,000 | ~2,100,000 | ~$0.46 |

---

**Full ScraperAPI Plan Comparison Table**

All currently available plans as of mid-2026, including the newly launched Growth-tier plans:

| Plan | Monthly Price | Annual Price (per mo) | API Credits | Threads | Geotargeting | Pay-as-you-go | Get Started |
|---|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000/mo | 5 | None | ✗ | 👉 [Start Free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Hobby** | $49 | ~$44.10 | 100,000/mo | 20 | US & EU only | ✗ | 👉 [Get Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149 | ~$134.10 | 1,000,000/mo | 50 | US & EU only | ✗ | 👉 [Get Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299 | ~$269.10 | 3,000,000/mo | 100 | 50+ countries | ✗ | 👉 [Get Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** | $475 | ~$427.50 | 5,000,000/mo | 200 | 50+ countries | ✓ | 👉 [Get Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** *(Growth)* | $975 | — | 10,500,000/mo + 250K bonus | 300 | 50+ countries | ✓ | 👉 [Get Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** *(Growth)* | $1,975 | — | 21,500,000/mo + 500K bonus | 500 | 50+ countries | ✓ | 👉 [Get Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 5,000,000+/mo | 200+ | Full custom | ✓ | 👉 [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**Critical plan restrictions to know before buying:**

- **Hobby and Startup** are limited to US and EU proxies — no country-level geotargeting outside those regions
- **Geotargeting across 50+ countries** requires Business ($299/month
