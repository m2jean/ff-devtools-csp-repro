# Firefox DevTools Debugger CSP Source Load Reproduction

Minimal reproduction for a Firefox DevTools Debugger bug where viewing the HTML source of a page with `default-src 'none'; script-src 'unsafe-inline'` fails with `NS_ERROR_CONTENT_BLOCKED` (`0x805e0006`).

Live URL: https://m2jean.github.io/ff-devtools-csp-repro/

## Steps to Reproduce

1. In Firefox (153+), make sure DevTools is **closed**, then open https://m2jean.github.io/ff-devtools-csp-repro/ in a new tab.
   *(Note: If DevTools is already open while loading or reloading the page, Firefox's `HTMLSourcesCache` records the HTML directly from the parser and bypasses the network/cache re-fetch.)*
2. Open DevTools **Debugger** (`Ctrl+Shift+Z` / `Cmd+Option+Z`, or `F12` -> **Debugger**).
3. In the **Sources** tree, expand `m2jean.github.io` -> `ff-devtools-csp-repro` and click `(index)`.

## Actual Result (Firefox)

- **Console:**
  ```
  Content-Security-Policy: The page’s settings blocked the loading of a resource (default-src) at https://m2jean.github.io/ff-devtools-csp-repro/ because it violates the following directive: “default-src 'none'”
  ```
- **Debugger:**
  ```
  Error loading this URI: targetFront.getSourceContentForResource failed: Error: Protocol error (Error): Could not load the source for https://m2jean.github.io/ff-devtools-csp-repro/.
  [Exception... "Failed to open input source 'https://m2jean.github.io/ff-devtools-csp-repro/'"  nsresult: "0x805e0006 (NS_ERROR_CONTENT_BLOCKED)"  location: "JS frame :: resource://devtools/shared/DevToolsUtils.js :: mainThreadFetch/< :: line 728"  data: yes]
  ```

## Expected Result (Edge / Chromium, Firefox < 153)

Debugger displays the HTML source of `(index)`.

## Why Both Pieces Are Needed

1. `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; img-src data:">`: allows the inline `<script>` to execute while blocking `TYPE_OTHER` (`default-src`) loads against the document's CSP. (`img-src data:` + `<link rel="icon" href="data:,">` simply avoids unrelated `/favicon.ico` CSP noise.)
2. `window.addEventListener("click", function keepScriptAlive() {})`: keeps a function closure from the inline `<script>` alive in SpiderMonkey across garbage collection. Without a live closure, GC collects a one-shot inline script before DevTools opens (causing Debugger to show *"This page has no sources."*, and reloading with DevTools open then populates `HTMLSourcesCache`).

## Root Cause

Regressed by Firefox [bug 1758454](https://bugzilla.mozilla.org/show_bug.cgi?id=1758454) (`885cd635d2e1`), which passed `window` to `DevToolsUtils.mainThreadFetch` in `SourcesManager._fetchURLContents`. That sets `loadingNode = window.document` with `nsIContentPolicy::TYPE_OTHER` (`isInDevToolsContext = true`), causing the page's own CSP (`default-src 'none'`) to block DevTools' internal source fetch when `HTMLSourcesCache` was not active during page load. Related: [bug 2100399](https://bugzilla.mozilla.org/show_bug.cgi?id=2100399).
