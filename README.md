# How to Use ScraperAPI with Scrapy: Complete Integration Guide — Which Method Is Best for Your Spider? Does It Actually Stop Bans? How to Configure settings.py? (Includes Full Plan Comparison & Free Trial Tips)

If you've spent any time building Scrapy spiders at scale, you already know the pattern. Everything works beautifully on page one. Then you hit 50 requests, and suddenly you're getting 403s. By request 200, your IP is fully blocked. You add rotating proxies, spend two days debugging middleware, and by the time it works you've burned a week just on infrastructure that has nothing to do with the actual data you wanted.

That's the problem ScraperAPI was built to solve — and the reason pairing it with Scrapy specifically is such a natural fit. Scrapy is a powerful, production-grade framework. ScraperAPI handles the messy stuff: proxy rotation across 40M+ IPs, CAPTCHA bypassing, automatic retries, header management, and JavaScript rendering. Combine them and you get a scraper that actually runs at scale without you babysitting it.

This guide walks through every integration method — from a 3-line code change to full middleware configuration — explains which approach fits which situation, and covers the settings.py tweaks that most tutorials skip. By the end, your spider should be ready to handle real-world scraping at whatever volume you need.

👉 [Start your ScraperAPI free trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## Why Scrapy Alone Eventually Hits a Wall

Scrapy is genuinely excellent at what it does. Its asynchronous request engine, built-in item pipelines, and CSS/XPath selectors are hard to beat for building structured scrapers fast. But the framework itself has no opinion about *how* to stay undetected — that's entirely up to you.

The usual DIY checklist: rotate user agents, add delays, handle cookies, manage sessions, deal with CAPTCHAs, maintain a working proxy pool that doesn't burn out. Each one of those is solvable in isolation. Together, they become a maintenance burden that compounds as your target site's anti-bot system adapts.

ScraperAPI offloads all of that into a single API call. Your Scrapy spider keeps doing exactly what Scrapy spiders do — it just sends requests through ScraperAPI instead of directly, and ScraperAPI handles the rest transparently.

---

## Three Ways to Integrate ScraperAPI with Scrapy

There are three distinct integration methods, each with real tradeoffs. This isn't a "pick whichever" situation — the right method depends on how much control you need and how much code you want to write.

### Method 1: API Endpoint (Most Flexible)

This is the most explicit approach. You write a small helper function that reformats your target URL into an API request, then feed that into your normal Scrapy request flow.

Here's what a basic Scrapy spider looks like before integration:

python
import scrapy

class QuotesSpider(scrapy.Spider):
    name = "quotes"

    def start_requests(self):
        urls = [
            'https://quotes.toscrape.com/page/1/',
            'https://quotes.toscrape.com/page/2/',
        ]
        for url in urls:
            yield scrapy.Request(url=url, callback=self.parse)


And here's the same spider after adding the API endpoint integration:

python
import scrapy
from urllib.parse import urlencode

API_KEY = 'YOUR_API_KEY'

def get_scraperapi_url(url):
    payload = {'api_key': API_KEY, 'url': url}
    proxy_url = 'https://api.scraperapi.com/?' + urlencode(payload)
    return proxy_url

class QuotesSpider(scrapy.Spider):
    name = "quotes"

    def start_requests(self):
        urls = [
            'https://quotes.toscrape.com/page/1/',
            'https://quotes.toscrape.com/page/2/',
        ]
        for url in urls:
            yield scrapy.Request(url=get_scraperapi_url(url), callback=self.parse)


The change is minimal — you're just wrapping the target URL in the helper function before passing it to `scrapy.Request`. From Scrapy's perspective, it's sending a normal HTTP request to `api.scraperapi.com`. ScraperAPI receives it, fetches the real target, and returns the response.

**Best for:** Situations where you want to pass additional parameters (JS rendering, country targeting, custom sessions) on a per-request basis, since you can extend the `payload` dict with whatever options you need.

### Method 2: Python SDK (Fastest to Set Up)

If you'd rather skip writing the helper function, ScraperAPI has an official Python SDK that wraps the same logic. Install it first:

python
pip install scraperapi-sdk


Then the spider looks like this:

python
import scrapy
from scraper_api import ScraperAPIClient

client = ScraperAPIClient('YOUR_API_KEY')

class QuotesSpider(scrapy.Spider):
    name = "quotes"

    def start_requests(self):
        urls = [
            'https://quotes.toscrape.com/page/1/',
            'https://quotes.toscrape.com/page/2/',
        ]
        for url in urls:
            yield scrapy.Request(client.scrapyGet(url=url), callback=self.parse)


The `client.scrapyGet()` method is doing the same URL construction that the helper function does in Method 1 — it just comes pre-packaged. Less boilerplate, same result.

**Best for:** Rapid prototyping, small projects, or anyone who wants the path of least resistance to get something running.

### Method 3: Proxy Mode (Cleanest Separation of Concerns)

This approach treats ScraperAPI exactly like any other proxy — you set it in the `meta` parameter of your request, and every request routed through that meta configuration goes through the API automatically.

python
import scrapy

class QuotesSpider(scrapy.Spider):
    name = "quotes"

    def start_requests(self):
        urls = [
            'https://quotes.toscrape.com/page/1/',
            'https://quotes.toscrape.com/page/2/',
        ]

        meta = {
            "proxy": "https://scraperapi:YOUR_API_KEY@proxy-server.scraperapi.com:8001"
        }

        for url in urls:
            yield scrapy.Request(url=url, callback=self.parse, meta=meta)


One practical note: Scrapy skips SSL verification by default, so you don't need to disable it manually for proxy mode — it just works.

**Best for:** Teams already using proxy middleware in an existing codebase. Swapping the proxy address for ScraperAPI's is often a one-line change. Also useful when you want to keep the target URL clean and readable in your spider code.

---

## Unlocking Advanced ScraperAPI Features in Your Spider

The real power of the API endpoint method is that you can layer in additional parameters to handle trickier targets. Here's a quick reference:

| Parameter | What It Does | Credit Cost |
|---|---|---|
| `render=true` | Renders JavaScript before returning HTML | +10 credits/request |
| `country_code=us` | Uses proxies geolocated in the specified country | Included (Business+ for global) |
| `premium=true` | Routes through residential/mobile IPs | +10 credits/request |
| `session_number=123` | Reuses the same IP across requests | Included |
| `keep_headers=true` | Passes your custom headers through unchanged | Included |
| `device_type=mobile` | Uses mobile user agents | Included |
| `autoparse=true` | Returns parsed JSON instead of raw HTML (select sites) | Included |

For example, if you're scraping a heavily JavaScript-driven site, you'd extend the payload in your helper function like this:

python
def get_scraperapi_url(url):
    payload = {'api_key': API_KEY, 'url': url, 'render': 'true'}
    proxy_url = 'https://api.scraperapi.com/?' + urlencode(payload)
    return proxy_url


That single `'render': 'true'` flag triggers a headless browser render on ScraperAPI's end. Your spider gets back the fully rendered HTML just as a real browser would see it — no Playwright or Selenium setup required on your end.

---

## The settings.py Configuration That Most Tutorials Skip

Getting the integration code right is step one. Getting the Scrapy configuration right is what separates a spider that technically works from one that actually performs well.

These are the settings you should review in `settings.py` for any ScraperAPI-integrated project:

### Concurrency

ScraperAPI's throughput scales with your plan's concurrent thread limit. Set `CONCURRENT_REQUESTS` to match:

python
## settings.py

CONCURRENT_REQUESTS = 5   # Free Plan: 5 threads
# CONCURRENT_REQUESTS = 20  # Hobby Plan: 20 threads
# CONCURRENT_REQUESTS = 50  # Startup Plan: 50 threads
# CONCURRENT_REQUESTS = 100 # Business Plan: 100 threads


Under-setting this leaves performance on the table. Over-setting it beyond your plan's thread limit won't cause errors, but it won't help either — requests will queue.

### Download Delay

This one catches people. Scrapy's default behavior adds delays between requests to be polite to servers. With ScraperAPI managing the actual outbound connections, that delay is just slowing you down without any benefit. Comment out or remove:

python
## settings.py

# DOWNLOAD_DELAY = 1
# RANDOMIZE_DOWNLOAD_DELAY = True


### Retries

ScraperAPI returns a 500 status code for failed requests and doesn't charge for them. Scrapy's built-in retry middleware will automatically re-attempt those. Set it to 3:

python
## settings.py

RETRY_TIMES = 3


### robots.txt

If you're routing requests through the API endpoint (Method 1 or 2), Scrapy's default behavior of checking the target site's `robots.txt` will try to fetch it from `api.scraperapi.com`, which isn't what you want. Disable it:

python
## settings.py

ROBOTSTXT_OBEY = False


Your final `settings.py` additions should look something like this:

python
## settings.py

ROBOTSTXT_OBEY = False
CONCURRENT_REQUESTS = 20  # Adjust to match your plan
RETRY_TIMES = 3
# DOWNLOAD_DELAY = 1        # Disabled — not needed with ScraperAPI
# RANDOMIZE_DOWNLOAD_DELAY  # Disabled


---

## Custom Headers: When You Need Full Control

By default, ScraperAPI picks the header configuration most likely to succeed for your target — which covers the majority of cases well. But occasionally a specific site needs particular headers, or you're working with an authenticated endpoint. In those cases, add `keep_headers=true` to your payload and send headers as you normally would in Scrapy:

python
def get_scraperapi_url(url):
    payload = {'api_key': API_KEY, 'url': url, 'keep_headers': 'true'}
    proxy_url = 'https://api.scraperapi.com/?' + urlencode(payload)
    return proxy_url

class QuotesSpider(scrapy.Spider):
    name = "quotes"

    def start_requests(self):
        urls = ['https://quotes.toscrape.com/page/1/']
        headers = {"X-Custom-Header": "my-value"}
        for url in urls:
            yield scrapy.Request(
                url=get_scraperapi_url(url),
                headers=headers,
                callback=self.parse
            )


ScraperAPI passes your headers through to the target as-is, rather than substituting its own.

---

## The Credit System: What You're Actually Paying For

This is the part of ScraperAPI that confuses people most — and it's worth understanding before you commit to a plan.

Every plan gives you a monthly bucket of API credits. But not every request costs the same number of credits. The base rate is 1 credit for a standard, unprotected page. The cost goes up for certain domains and optional parameters:

- **Standard page**: 1 credit
- **Amazon**: 5 credits
- **Google / Bing**: 25 credits
- **LinkedIn**: 30 credits
- **Cloudflare-protected site**: +10 credits on top of base cost
- **`render=true` (JS rendering)**: +10 credits
- **`premium=true` (residential IPs)**: +10 credits

So if you're scraping Amazon with JavaScript rendering enabled, that's 15 credits per successful request. A "100,000 credit" Hobby plan gets you roughly 6,600 Amazon scrapes in that configuration — not 100,000. Running your test targets through ScraperAPI's dashboard cost estimator before choosing a plan is the single most useful thing you can do.

On the positive side: you're only billed for successful requests. A failed scrape (anything that doesn't return a 200 or 404) costs you nothing.

---

## ScraperAPI Plans: Full Comparison Table

Here's the complete current lineup. All paid plans include JS rendering, premium proxies, rotating proxy pools, CAPTCHA/anti-bot bypass, automatic retries, custom headers, custom sessions, unlimited bandwidth, and a 99.9% uptime guarantee. The differences between tiers are volume, concurrency, geotargeting scope, and pay-as-you-go availability.

| Plan | Monthly Price | Annual Price | API Credits/Month | Concurrent Threads | Geotargeting | Pay-As-You-Go |
|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000 | 5 | US & EU | ❌ |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU | ❌ |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU | ❌ |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global | ❌ |
| **Scaling** | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | ✅ |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | ✅ |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | ✅ |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | ✅ |

A few things worth flagging:

- **Geotargeting is gated.** Hobby and Startup are limited to US and EU proxies only. If you need country-level targeting anywhere else, Business is your floor.
- **Pay-as-you-go overflow starts at Scaling.** On Hobby, Startup, and Business, hitting your credit ceiling mid-month means upgrading or contacting support — there's no automatic overflow.
- **Credits don't roll over.** Your balance resets at renewal, so sizing to actual monthly usage matters more than having buffer.
- **Annual billing gives you 10% off** automatically — no coupon code needed.

👉 [Compare all ScraperAPI plans and start free](https://www.scraperapi.com/?fp_ref=coupons)

---

## Which Plan Actually Makes Sense for Your Scrapy Project?

Matching yourself to the right plan isn't about the raw credit number — it's about understanding your actual per-request cost given what you're scraping.

**Free Plan (1,000 credits/month, 5 threads):** Good for testing the integration works, confirming your spider logic is correct, and getting a baseline on credit consumption. Not a working production setup for anything beyond toy projects.

**Hobby ($49/mo, 100K credits, 20 threads):** The right starting point for personal projects, small side projects, or early prototypes scraping ordinary (non-Amazon, non-Google) pages. If your target is primarily plain web pages without heavy anti-bot systems, 100K credits goes a long way.

**Startup ($149/mo, 1M credits, 50 threads):** Makes sense once you're running recurring jobs — a small SaaS product, a regular competitive intelligence workflow, or an agency running scraping for a handful of clients. The jump from 100K to 1M credits is significant, and 50 concurrent threads meaningfully improves throughput.

**Business ($299/mo, 3M credits, 100 threads):** The first tier with global geotargeting, which matters the moment your use case requires proxies outside the US/EU. Also the first tier with unlimited analytics history in your dashboard.

**Scaling and above:** At this point you've moved from "which plan" to "how do we keep this predictable at high volume." Pay-as-you-go overflow means you never hit a hard wall mid-month, and the thread counts (200+) start to matter for large parallel crawls.

---

## Real-World Validation: What Users Actually Say

ScraperAPI holds a **4.5/5 on Trustpilot** with consistently positive feedback across independent review platforms. The patterns in user reviews are fairly consistent: the API is straightforward to integrate into existing scrapers, the documentation is clean, and the support team is responsive when things go sideways.

The most common frustration isn't reliability — it's the credit math being less intuitive than the headline numbers suggest. Users who go in expecting 100,000 requests from a 100,000-credit Hobby plan, then hit Amazon at 5 credits per request, feel misled. Users who understand the multiplier system upfront tend to be satisfied with the service.

The other thing that comes up regularly in independent testing: ScraperAPI performs very well on high-traffic mainstream sites (Amazon, e-commerce, GitHub, news sites) and somewhat less consistently on sites with aggressive, frequently-updated anti-bot infrastructure. For most Scrapy use cases — product data, competitor monitoring, SERP tracking, market research — that's not a limiting factor.

---

## Quick Setup Checklist Before You Go Live

Before pointing your Scrapy spider at production targets through ScraperAPI, run through this:

1. **Grab your API key** from the ScraperAPI dashboard after signing up
2. **Choose your integration method** — API endpoint for maximum parameter control, SDK for speed, proxy mode for clean code separation
3. **Update `settings.py`**: set `ROBOTSTXT_OBEY = False`, match `CONCURRENT_REQUESTS` to your plan's thread limit, set `RETRY_TIMES = 3`, disable download delays
4. **Test on your actual target** — use the 5,000-credit trial to run real requests against the sites you'll actually scrape, not a test site
5. **Check the dashboard cost estimator** to see your real per-request credit cost before committing to a plan
6. **Choose annual billing** if you're committing — automatic 10% discount, no code needed

That's genuinely the full setup. The integration itself is a few lines of code. The configuration questions in `settings.py` are where most people leave performance on the table without realizing it.

👉 [Get your free API key and 5,000 trial credits here](https://www.scraperapi.com/?fp_ref=coupons)

---

## Frequently Asked Questions

**Does ScraperAPI work with Scrapy's `SitemapSpider`?**
Yes. The integration is the same — wrap the URLs extracted from the sitemap with your `get_scraperapi_url()` helper before passing them to Scrapy requests. The sitemap fetching itself can also be routed through ScraperAPI by overriding `start_requests`.

**Do I need to disable Scrapy's AutoThrottle?**
If you're using AutoThrottle, it will add delays between requests automatically. With ScraperAPI managing concurrency on its end, AutoThrottle isn't doing you any favors — it's just slowing you down. Disable it or leave it unconfigured.

**What happens when a request fails?**
ScraperAPI returns a 500 status and doesn't charge you for the failed request. With `RETRY_TIMES = 3` in your settings, Scrapy will automatically retry those. Per ScraperAPI, over 97% of requests succeed on the first try, and virtually 100% succeed within 3 retries for reachable sites.

**Can I use ScraperAPI with Scrapy's `ItemLoader` and pipelines?**
Yes, completely. The API just handles the HTTP layer — the response your spider parses is normal HTML/JSON. Everything downstream in your Scrapy pipeline works exactly as it would without the integration.

**Is there a way to test which integration method performs best for my use case?**
Use the 5,000-credit free trial and try all three methods against your real targets. Credit consumption is the same regardless of integration method, so the comparison is purely about code structure and your workflow preferences.

---

If your Scrapy spiders keep getting blocked and your proxy setup keeps breaking, the honest answer is that the maintenance cost of rolling your own anti-detection stack usually exceeds whatever you'd pay for ScraperAPI at the volume you need. The integration is genuinely a few lines of code. The hard part — staying undetected at scale — is handled on the other side of the API call.

👉 [Start your ScraperAPI free trial — no credit card, 5,000 credits ready to use](https://www.scraperapi.com/?fp_ref=coupons)
