# Comparisons

<img src="https://github.com/feder-cr/invisible_playwright/releases/download/article-views/comparisons.png" width="1" height="1" alt="">

Most comparisons in this space put tools side by side that are not actually
comparable: a page-level script against a patched binary, a Chromium tool against a
Firefox one. These pages try not to do that. Each one names the layer the comparison
actually happens at, states plainly where the other tool covers more, and does not
claim an advantage it could not verify against the other project's own source or
documentation.

Start with [Three ways to make Playwright undetected](playwright-stealth-levels)
if you want the map before the individual matchups - it's the frame every comparison
below sits inside.

## The tools at a glance

Three columns decide most of the question: which browser the tool drives, which layer it
patches, and whether that layer is readable from inside the page. A page-level patch is a
script a detector can find. A driver-level patch is outside the page but still above the
browser. An engine-level patch changed the binary, so there is no lie left to read back.

| Tool | Browser | Patch layer | Language |
|---|---|---|---|
| invisible_playwright | Firefox | engine (C++) | Python |
| [Camoufox](vs-camoufox) | Firefox | engine (C++) | Python |
| [Patchright](vs-patchright) | Chromium | driver | Python, Node |
| [rebrowser-patches](vs-rebrowser-patches) | Chromium | driver (CDP `Runtime.enable`) | Node |
| [undetected-playwright](vs-undetected-playwright) | Chromium | driver | Python |
| [nodriver](vs-nodriver) | Chrome | driverless CDP | Python |
| [undetected-chromedriver](vs-undetected-chromedriver) | Chrome | driver | Python |
| [pydoll](vs-pydoll) | Chrome | driverless CDP | Python |
| [zendriver](vs-zendriver) | Chrome | driverless CDP | Python |
| [selenium-driverless](vs-selenium-driverless) | Chrome | raw CDP | Python |
| [playwright-stealth](vs-playwright-stealth) | any | page (injected JS) | Python |
| [playwright-extra stealth](vs-playwright-extra-stealth) | Chromium | page (injected JS) | Node |
| [fingerprint-suite](vs-fingerprint-suite) | any | page (injection) | Node |
| [curl-cffi](vs-curl-cffi) | none, HTTP client | TLS only | Python |

The layer is not a ranking. A driver-level patch on Chromium reaches things a Firefox
build cannot, because it is on the browser most of the web is tuned for, and an HTTP
client with a real TLS fingerprint beats every browser on cost when the page does not
need rendering. Each page below states where the other tool covers more.

## Concepts and the map

- [Three ways to make Playwright undetected](playwright-stealth-levels) - The three levels stealth tools work at - page, driver, engine - and what each reaches.
- [Firefox or Chromium for anti-detect automation](firefox-vs-chromium-antidetect) - No CDP surface and one identity, traded against Firefox's smaller traffic share.
- [Chromium is not Chrome, and detectors know the difference](chromium-is-not-chrome) - Chrome for Testing plays H.264 but fails a Widevine DRM check no patch closes.
- [WebDriver BiDi vs CDP: does the new protocol hide you](bidi-vs-cdp-detection) - BiDi standardizes the control wire, but automation leaks live in the page, not the protocol.
- [Do I need an anti-detect browser or just Playwright?](do-i-need-an-antidetect-browser) - What a paid anti-detect GUI adds over stock Playwright driving a patched Firefox.
- [Migrating from Puppeteer to Playwright for stealth](migrate-puppeteer-to-playwright-stealth) - The near one-to-one API mapping, and what changes for detection off the CDP stack.
- [Migrating from Selenium to Playwright for stealth](migrate-selenium-to-playwright-stealth) - Map driver.get and find_element to page.goto and locators, dropping the WebDriver server.
- [Why Playwright Locators Never Throw StaleElementReferenceException](playwright-vs-selenium-stale-element-reference) - Selenium's WebElement holds a live reference that goes stale; Playwright's Locator re-resolves on every action.
- [How to Read a Stealth-Browser Benchmark Without Being Misled](how-to-read-a-stealth-browser-benchmark) - What to check before trusting a comparison, including this project's own, since almost every published one ranks itself first.
- [Web Scraping Proxy Costs: Build vs. Buy Your Stealth Stack](web-scraping-proxy-costs-build-vs-buy) - Proxy spend, engineering maintenance time and vendor lock-in, without the invented totals most build-vs-buy pages lead with.
- [Selenium vs Playwright: the actual differences](difference-between-selenium-and-playwright) - Protocol, driver architecture and auto-waiting compared from each project's own docs, plus the one difference neither's docs foreground.
- [Alternative Chromium browsers for automation](alternative-chromium-browsers-for-automation) - Brave, Edge, Opera, Vivaldi: what actually differs between the forks, and why none of it touches the CDP-level tells that matter.
- [Browser automation testing tools, and where each one actually fits](browser-automation-testing-tools) - Playwright, Selenium, Cypress, Puppeteer by what they were each built to test, not by feature-list length.

## Patched-engine, driver-patch and stealth-plugin tools

- [invisible_playwright vs Camoufox: two patched Firefoxes](vs-camoufox) - Both patch Firefox in C++; how each builds its fingerprint and whether a run replays.
- [invisible_playwright vs Patchright: driver vs engine](vs-patchright) - Patchright patches the Playwright driver on Chromium; this patches Firefox itself. Often you need both.
- [invisible_playwright vs rebrowser-patches: the same CDP fix](vs-rebrowser-patches) - Fixes the Runtime.enable CDP leak on Chromium; reaches neither Firefox nor fonts, GPU, canvas, audio.
- [undetected-playwright vs a patched Firefox binary](vs-undetected-playwright) - Hides Playwright's init-script and bindings tells; a patched Firefox closes the fingerprint layer.
- [invisible_playwright vs playwright-stealth: page vs engine](vs-playwright-stealth) - playwright-stealth patches the page in about four lines; this rebuilds the engine.
- [playwright-extra stealth plugins vs a patched browser](vs-playwright-extra-stealth) - Applies stealth plugins as injected JavaScript a detector reads back; a patched engine compiles them in.
- [invisible_playwright vs fingerprint-suite: injection vs engine](vs-fingerprint-suite) - fingerprint-suite injects a generated fingerprint into a page; this sets it in the engine.
- [invisible_playwright vs playwright-with-fingerprints](vs-playwright-with-fingerprints) - Injects remote-service fingerprints into a Windows-only, ageing Chromium build, and what that trade costs.
- [puppeteer-real-browser vs invisible_playwright](vs-puppeteer-real-browser) - Node plus real Chrome with runtime property patches vs Python plus Firefox with compiled spoofs.

## CDP and driverless Chrome tools

- [invisible_playwright vs nodriver and undetected-chromedriver](vs-nodriver) - Chrome-only tools, not Playwright forks; neither hides IP or fingerprint, by their own docs.
- [pydoll vs invisible_playwright: CDP without a driver](vs-pydoll) - pydoll drives Chrome over CDP with no chromedriver; this ships seed-consistent Firefox surfaces.
- [zendriver vs invisible_playwright: Chrome CDP vs Firefox](vs-zendriver) - zendriver drives Chrome over CDP; this drives a patched Firefox with cross-checked surfaces.
- [selenium-driverless vs invisible_playwright stealth](vs-selenium-driverless) - Drops chromedriver by driving Chrome over raw CDP but leaves rendering and TLS stock.
- [invisible_playwright vs SeleniumBase UC Mode](vs-seleniumbase-uc-mode) - UC Mode detaches chromedriver but never changes the engine, GPU, fonts, canvas or TLS.
- [undetected-chromedriver vs a patched Firefox browser](vs-undetected-chromedriver) - Strips the driver's cdc_ and webdriver leaks but ships a stock Chromium fingerprint.
- [invisible_playwright vs Ulixee Hero](vs-ulixee-hero) - Replayed emulation on stock Chromium vs a fingerprint decided natively in patched Firefox.

## Non-Playwright frameworks and HTTP-client libraries

- [botasaurus vs invisible_playwright: framework vs library](vs-botasaurus) - Batteries-included Chrome scraping framework vs a patched-Firefox engine driven with stock Playwright.
- [invisible_playwright vs Scrapling](vs-scrapling) - Scrapling is an adaptive parser, not a stealth engine; its ceiling is whichever browser it wraps.
- [scrapy-playwright vs a patched Firefox for stealth](vs-scrapy-playwright) - Runs stock Playwright inside Scrapy; point the handler at a patched Firefox and keep the scheduler.
- [invisible_playwright vs DrissionPage](vs-drission-page) - Fuses an HTTP session mode and a CDP browser mode, each failing a different check half.
- [curl_cffi vs invisible_playwright: TLS client vs browser](vs-curl-cffi) - Replays a browser's TLS and HTTP/2 at byte level but runs no JavaScript.
- [invisible_playwright vs hrequests](vs-hrequests) - A hybrid TLS-impersonating HTTP client plus a browser mode with injected fingerprints.
- [tls-client vs a real browser: when TLS is enough](vs-tls-client) - When JA3/HTTP2 socket spoofing suffices on JSON and HTML, and where JS forces a full browser.

- [invisible_playwright vs browser-use: different jobs](vs-browser-use) - An LLM-driven agent framework against an engine you drive yourself, and where each one fits.

## Unmaintained tools

- [puppeteer-extra-plugin-stealth: unmaintained since 2024](puppeteer-extra-stealth-unmaintained) - No real update since mid-2024; old patches still work but the checklist froze.
- [pyppeteer's own maintainer says to switch to Playwright](pyppeteer-unmaintained-playwright) - Its README calls it unmaintained and points to playwright-python; what switching does not fix.
- [selenium-stealth hasn't been updated since December 2021](selenium-stealth-unmaintained) - Last commit December 2021; what its property patches still do and what to check today.
- [Splash is unmaintained, and it was never a real browser](splash-unmaintained-qtwebkit) - A QtWebKit render service reporting an engine no real browser ships, which no spoof reaches.

