# Using invisible_playwright with CodeceptJS

<img src="https://github.com/oss-invisible/playwright/releases/download/article-views/codeceptjs.png" width="1" height="1" alt="">

**CodeceptJS is not supported for the seeded identity.** Two facts, each enough on its own:

- The engine refuses preferences sent by the client, so a `firefoxUserPrefs` entry in the
  helper config makes the launch fail. The identity has to be written into a profile folder
  before the browser starts, as
  [the official client route](../stock-playwright-patched-binary.md) does.
- CodeceptJS does open a persistent profile when `userDataDir` is set, but it appends a
  timestamp to the path (`lib/helper/Playwright.js`, checked on the `4.x` branch), so it
  opens a new, empty folder and never the one the core wrote.

`executablePath` alone would start the patched binary with no profile, which carries no
seeded identity. This project does not test that setup.

## What to do instead

Drive the browser from Python with `InvisiblePlaywright(seed=...)`, which builds the
identity and carries the proxy and the humanised pointer.

## Short answers to the questions that lead here

**Does CodeceptJS support a custom Firefox executable?** It passes the keys under
`helpers.Playwright.firefox` to Playwright's launch, `executablePath` among them. That
does not give the browser an identity.

**Can I pass `firefoxUserPrefs`?** No. The engine refuses it.

**Can I point `userDataDir` at a profile the core wrote?** No. CodeceptJS opens a copy of
the path with a timestamp added, not the folder itself.

