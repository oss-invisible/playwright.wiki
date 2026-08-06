# Scraping with Playwright

The rest of the Guides explain how a single surface gives you away. This group is the
other direction: a concrete task, in order, with the code that does it and the specific
thing that breaks it.

Every page here is written against a real browser rather than a generic recipe. The
launch is a two-line change from stock Playwright, the browser returned is a real
Playwright `Browser` with no wrapped subset to learn, and each how-to carries at least one
mistake we made first, measured and fixed rather than assumed.

Start with [how to scrape without getting blocked](how-to-scrape-without-getting-blocked)
for the model that orders the rest, then pick the task you have.

## Get past blocking

- [How to scrape without getting blocked](how-to-scrape-without-getting-blocked) - Blocking is five independent layers; fix them cheapest first, looking real beats rotating agents.
- [How to avoid bot detection with Playwright](how-to-avoid-bot-detection-playwright) - navigator.webdriver patches are level one; a patched engine reaches the rest, with runnable code.
- [How to scrape a site that blocks headless browsers](how-to-scrape-headless-blocked) - Headless is rarely the block; fix the GPU, font and screen tells instead.
- [How to run Playwright in Docker without getting detected](how-to-run-playwright-docker-undetected) - Run in Docker with a real GPU, font set and screen, not six tells.
- [How to rotate proxies when scraping with Playwright](how-to-rotate-proxies-playwright) - A proxy per session, SOCKS5 auth, DNS through the proxy, exit IP matching timezone.
- [How to scrape geotargeted content with Playwright](how-to-scrape-geotargeted-content-playwright) - Timezone, locale, number format and geolocation must all agree with the proxy exit IP.
- [How to rate limit your own Playwright scraper](how-to-rate-limit-your-scraper-playwright) - Request velocity is a scored signal; throttle with a minimum gap, jitter, concurrency caps.
- [Handle 403 and 429 backoff mid-scrape in Playwright](how-to-handle-403-429-backoff-mid-scrape-playwright) - Read 403 and 429 off the response event, honor Retry-After, back off, keep the identity.
- [How to retry failed requests when scraping Playwright](how-to-retry-failed-requests-playwright) - Retry with a total time-and-attempt budget; aggressive retries raise a velocity signal.

## Page mechanics: waiting, pagination and crawl flow

- [How to wait for content to load in Playwright](how-to-wait-for-page-load-playwright) - Why networkidle stalls on long-poll and websockets, and when wait_for_selector or wait_for_function fits.
- [Wait for a specific API response in Playwright](wait-for-specific-api-response-playwright) - Use page.expect_response with a URL predicate, read the JSON at source, and waiting's one limit.
- [How to scrape infinite scroll pages with Playwright](how-to-scrape-infinite-scroll-playwright) - A loop that waits for content growth, not a fixed sleep; when to stop, how to dedupe.
- [Scrape load-more button pages with Playwright](how-to-scrape-load-more-button-playwright) - Re-query the button each round, wait for the count to grow, vary the click timing.
- [How to scrape paginated pages with Playwright](how-to-scrape-paginated-pages-playwright) - Numbered and next-page pagination without the context-destroyed crash: re-query after every page turn.
- [Scrape nested pagination with Playwright](how-to-scrape-nested-pagination-playwright) - Two cursors: keep the outer position across inner navigations, pace the tree, one identity.
- [Scrape an SPA that changes URL via history API](how-to-scrape-spa-history-url-changes-playwright) - history.pushState with no page load: wait on route and DOM markers, capture the view XHR.
- [Crawl list pages to detail pages with Playwright](how-to-crawl-list-to-detail-pages-playwright) - Two phases: collect card links, visit each detail URL, re-associate data, pace the fan-out.
- [How to extract links and build a crawl frontier in Playwright](how-to-extract-links-crawl-frontier-playwright) - Resolve absolute URLs, strip tracking params, filter same-origin, and dedup with a visited set.
- [How to scrape a sitemap.xml with Playwright](how-to-scrape-a-sitemap-playwright) - Walk the index-to-urlset tree, decompress the .xml.gz leaves, recrawl only changed lastmod URLs.

## Forms, widgets and page controls

- [Scrape search results by driving a form in Playwright](how-to-scrape-search-results-form-playwright) - Fire the input and change events, get past a JS-gated submit, tell results from zero-results.
- [Scrape autocomplete and typeahead inputs with Playwright](how-to-scrape-autocomplete-typeahead-playwright) - These inputs ignore fill(); type per character to fire the debounced XHR, wait for the listbox.
- [Scrape date-picker calendars with Playwright](how-to-scrape-date-picker-calendar-playwright) - Page between months, skip disabled cells, click to commit, sweep a range under one identity.
- [Scrape a multi-step wizard flow with Playwright](how-to-scrape-multi-step-wizard-flow-playwright) - Complete each step in order, carry the per-step tokens, keep one identity for the whole flow.
- [How to handle cookie consent banners in Playwright](how-to-handle-cookie-consent-banners-playwright) - The accept button sits in a cross-origin iframe; use frame_locator, not force=True.
- [How to handle popups and modals in Playwright](how-to-handle-popups-and-modals-playwright) - Separate in-page modals, native dialogs and new tabs, and use the right API for each.
- [How to scrape iframe content with Playwright](how-to-scrape-iframe-content-playwright) - Use frame_locator for same-origin frames; cross-origin iframes fail for a process-isolation reason.
- [How to scrape shadow DOM content with Playwright](how-to-scrape-shadow-dom-playwright) - Locators pierce open shadow roots automatically; closed roots stay unreachable by design.
- [Scrape a map-based search with Playwright](how-to-scrape-map-based-search-playwright) - Capture the bounding-box marker XHR, pan and zoom, grid the viewport to cover the area.
- [How to scrape map-based local results with Playwright](how-to-scrape-map-based-local-results-playwright) - Drive the viewport, capture the bounds-keyed XHR per step, tile an area through an in-region proxy.

## Extracting content and structured data

- [How to extract JSON-LD structured data with Playwright](how-to-extract-json-ld-structured-data-playwright) - Parse JSON-LD and @graph instead of fragile selectors; an empty result reads as a blocked page.
- [How to extract Open Graph and meta tags with Playwright](how-to-extract-open-graph-metadata-playwright) - Read the rendered head after JS, resolve relative og:image URLs, apply og:title fallbacks.
- [How to scrape HTML tables with Playwright](how-to-scrape-html-tables-playwright) - Pull the whole table in one evaluate_all call, extract before navigating so no rows drop.
- [How to extract clean article text with Playwright](how-to-extract-clean-article-text-playwright) - Wait for the body, run a readability pass over page.content() to drop nav, ads and chrome.
- [How to scrape news article text with Playwright](how-to-scrape-news-article-text-playwright) - Pull headline, author and date from JSON-LD, isolate the article node, strip boilerplate.
- [Extract data from canvas charts with Playwright](how-to-extract-data-from-canvas-charts-playwright) - Read the data XHR or the chart library's JS state, not the noised pixels.
- [How to capture XHR and API responses in Playwright](how-to-capture-xhr-api-responses-playwright) - Capture JSON with page.on('response') and page.route() instead of parsing HTML.
- [How to scrape RSS and Atom feeds with Playwright](how-to-scrape-rss-atom-feeds-playwright) - Find the feed URL, fetch the XML through the browser, and parse both schemas.

## Files, images and media

- [How to download files with Playwright](how-to-download-files-playwright) - Use expect_download and save_as, keeping the transfer on the browser's proxied exit.
- [How to upload files with Playwright](how-to-upload-files-playwright) - Use set_input_files or expect_file_chooser; the driver fires trusted events, then verify it landed.
- [How to download images in bulk with Playwright](how-to-download-images-in-bulk-playwright) - Resolve lazy srcset and data-src to full-res URLs, then fetch the bytes inside the page session.
- [How to scrape image galleries with Playwright](how-to-scrape-image-galleries-playwright) - Scroll to trigger lazy tiles, take the widest srcset, open the lightbox for full-res.
- [Scrape lazy-loaded images with Playwright](how-to-scrape-lazy-loaded-images-playwright) - Read the data-src attribute off the DOM: no scrolling, no downloads. Scroll fallback included.
- [How to scrape video listings and metadata with Playwright](how-to-scrape-video-listings-and-metadata-playwright) - Pull exact duration, views and upload date from JSON-LD, fall back to overlays, page the grid.
- [How to take full-page screenshots with Playwright](how-to-take-full-page-screenshots-playwright) - Captured pixels are the true rendered image while the same page's canvas fingerprint is substituted.
- [How to generate a PDF with Playwright and Firefox](how-to-generate-pdf-with-playwright-firefox) - page.pdf() is Chromium-only; why it is unavailable, plus two capture routes that run on Firefox.

## Products, prices and shopping

- [How to scrape e-commerce product pages with Playwright](how-to-scrape-ecommerce-product-pages-playwright) - Price and stock live in a variant XHR; select each variant and cross-check the Product JSON-LD.
- [How to scrape product reviews with Playwright](how-to-scrape-product-reviews-playwright) - Reviews load from a separate endpoint behind a tab; drive the widget, dedupe on review id.
- [How to scrape reviews and ratings with Playwright](how-to-scrape-reviews-and-ratings-playwright) - Read star ratings from aria-label or CSS width, expand Read more, page the load more XHR.
- [How to track product prices with Playwright](how-to-track-product-prices-playwright) - Wait for the async price widget, keep one fingerprint per item, diff a saved daily time series.
- [How to track product stock and restocks with Playwright](how-to-track-product-stock-playwright) - Poll the per-variant availability XHR, diff the in-stock boolean, pace to read as one shopper.
- [How to scrape deals and coupon codes with Playwright](how-to-scrape-deals-and-coupon-codes-playwright) - Codes cloaked behind a reveal button: fire a trusted click, capture from tab, clipboard or XHR.
- [How to scrape location-based store prices with Playwright](how-to-scrape-local-store-prices-playwright) - Drive the store or ZIP picker, verify the location cookie stuck, then align proxy and timezone.
- [How to scrape restaurant menu data with Playwright](how-to-scrape-restaurant-menu-data-playwright) - Read JSON-LD first, fall back to the menu tab XHR, flatten category, size and variant prices.

## Listings, travel and live data by vertical

- [How to scrape real estate listings with Playwright](how-to-scrape-real-estate-listings-playwright) - Portals re-fetch from a map-bounds XHR and hide price and beds in detail-page JSON-LD.
- [How to scrape apartment rentals with Playwright](how-to-scrape-apartment-rentals-playwright) - Trigger the unit-availability XHR, read the per-floorplan price table, key rows on move-in date.
- [How to scrape vacation rental listings with Playwright](how-to-scrape-vacation-rental-listings-playwright) - Drive the date and guest inputs, read the fee-inclusive total from the pricing XHR, iterate windows.
- [How to scrape hotel room prices with Playwright](how-to-scrape-hotel-prices-playwright) - Drive the date and occupancy form, read the rate XHR: rates exist only when you query.
- [How to scrape flight prices with Playwright](how-to-scrape-flight-prices-playwright) - Wait for the results-complete signal instead of networkidle, then read the settled fare matrix.
- [How to scrape flexible-date fare calendars with Playwright](how-to-scrape-fare-calendars-playwright) - Wait for each month's price XHR before reading the grid, page forward across a seed-stable sweep.
- [How to scrape event and ticket listings with Playwright](how-to-scrape-event-and-ticket-listings-playwright) - Wait for the availability XHR, normalise event times to the source timezone, step the calendar.
- [How to scrape car listings with Playwright](how-to-scrape-car-listings-playwright) - Drive the faceted filter sidebar, wait on the results XHR, pull VIN and specs, then dedupe.
- [How to scrape classifieds listings with Playwright](how-to-scrape-classifieds-listings-playwright) - Align proxy region and timezone, harvest cards from the rotating feed, drive a contact-reveal click.
- [How to scrape business directory listings with Playwright](how-to-scrape-business-directory-listings-playwright) - Drive the search form, reveal click-gated phone and email, walk filtered pagination as one visitor.
- [How to scrape job postings with Playwright](how-to-scrape-job-postings-playwright) - Drive the faceted search filters, wait for the results XHR, and read the JobPosting JSON-LD.
- [How to scrape cryptocurrency prices with Playwright](how-to-scrape-cryptocurrency-prices-playwright) - Read WebSocket frames, not the flickering DOM node, and hold the feed open with a stable identity.
- [How to scrape stock and financial data with Playwright](how-to-scrape-stock-and-financial-data-playwright) - Scrape fundamentals from tables, capture the live quote stream at the WebSocket or polling XHR.
- [How to scrape sports scores and stats with Playwright](how-to-scrape-sports-scores-and-stats-playwright) - Read the score feed over a WebSocket, click each stat tab to trigger its XHR, one long session.
- [How to scrape forum and community threads with Playwright](how-to-scrape-forum-and-community-threads-playwright) - Walk the reply tree depth-first, expand collapsed branches over XHR, strip quoted text.
- [How to scrape social media profiles with Playwright](how-to-scrape-social-media-profiles-playwright) - Extract each virtualized batch before it scrolls out, parse abbreviated counts, reuse a session.

## Output, storage and data cleaning

- [How to scrape to CSV with Playwright](how-to-scrape-to-csv-playwright) - Correct delimiter and newline escaping, a UTF-8 BOM spreadsheets read, crash-safe incremental appends.
- [How to scrape to JSON Lines with Playwright](how-to-scrape-to-json-lines-playwright) - Why NDJSON, not one big array, is crash-safe for a long crawl, plus the flush rule.
- [How to export scraped data to Excel with Playwright](how-to-export-scraped-data-to-excel-playwright) - Export with openpyxl without turning SKUs, barcodes and lot codes into numbers or dates.
- [How to scrape into a SQLite database with Playwright](how-to-scrape-into-a-database-playwright) - Upsert on a natural key, one transaction per page, idempotent instead of piling up duplicates.
- [How to scrape into a pandas DataFrame with Playwright](how-to-scrape-into-a-pandas-dataframe-playwright) - Feed read_html page.content() for a rendered logged-in table, then fix the dtypes it guesses wrong.
- [How to clean scraped prices and dates with Playwright](how-to-clean-scraped-prices-and-dates-playwright) - Parse locale prices and relative dates into typed numbers and UTC timestamps.

## Sessions, scheduling and running at scale

- [How to scrape data behind a login with Playwright](how-to-scrape-behind-login-playwright) - Log in once with a fixed seed, save storage_state, and reuse it every run.
- [Resume an interrupted scrape with Playwright](how-to-resume-an-interrupted-scrape-playwright) - Write a durable checkpoint, skip completed work, re-validate the boundary, reload the seeded identity.
- [Incremental scraping: only new items since last run](how-to-scrape-only-new-items-incremental-playwright) - A high-water mark that stops at the first already-seen id, handling out-of-order inserts and edits.
- [How to use invisible_playwright in Docker](how-to-use-invisible-playwright-in-docker) - Install in Docker, fetch the patched Firefox at build time, and verify the fingerprint survives.
- [Can you run invisible_playwright serverless?](can-you-run-invisible-playwright-serverless) - Why the patched-Firefox download weight is the real blocker, and the container or worker pattern.
- [Run invisible_playwright headful on a server with Xvfb](run-invisible-playwright-headful-server-xvfb) - Run a real headful window on a headless Linux server with Xvfb, when headless already suffices.
- [Run invisible_playwright in GitHub Actions CI](run-invisible-playwright-in-github-actions) - A headless CI recipe caching the engine, and why a datacenter runner IP is the limit.
- [Run invisible_playwright in a Jupyter notebook](run-invisible-playwright-in-a-jupyter-notebook) - Why the sync API raises inside a kernel, and the await-in-a-cell fix for interactive sessions.
- [Run invisible_playwright in Celery task workers](run-invisible-playwright-in-celery-workers) - One browser per worker reused across tasks, the seed passed as a task argument for retries.
- [Use invisible_playwright in an Airflow DAG](use-invisible-playwright-in-an-airflow-dag) - One browser per task run, the seed stored as a param for reproducible retries.
- [Schedule invisible_playwright scrapes with cron](schedule-invisible-playwright-scrapes-with-cron) - A scrape firing at the same clock minute daily is detectable; jitter the schedule and pacing.
- [Wrap invisible_playwright in a FastAPI service](wrap-invisible-playwright-in-a-fastapi-service) - One browser kept alive by lifespan, a semaphore to bound concurrency, the cost of one server IP.
- [How to scrape pages in parallel with Playwright](how-to-scrape-multiple-pages-in-parallel-playwright) - Run many workers with asyncio.gather, one identity per worker; a shared fingerprint is the tell.
- [Run invisible_playwright concurrently with asyncio](run-invisible-playwright-concurrently-asyncio) - Bound parallel pages with a Semaphore, give each worker its own seed; concurrency is a speed lever.
- [Combine invisible_playwright with httpx for speed](combine-invisible-playwright-with-httpx-for-speed) - Clear the fingerprint-gated entry, export storage_state, hand cookies to httpx for cheap follow-up.
- [Use BeautifulSoup with invisible_playwright](use-beautifulsoup-with-invisible-playwright) - The browser does the fingerprint-real fetch, BeautifulSoup parses page.content(); BS4 does not evade detection.
- [Block images to speed up scraping (and when not to)](block-images-speed-up-playwright-scraping-page-route) - Blocking images with route.abort() cuts bandwidth, but a no-image waterfall is itself a tell.
- [Run stealth Playwright tests with pytest fixtures](stealth-playwright-tests-with-pytest-fixtures) - Wire pytest-asyncio fixtures: a session-scoped browser, a per-test seeded context, realness assertions.

