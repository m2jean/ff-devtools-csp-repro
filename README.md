# Firefox DevTools CSP Source Load Repro

Minimal reproduction for Firefox DevTools Debugger failing to load HTML source with `NS_ERROR_CONTENT_BLOCKED` when the page sets `default-src 'none'; script-src 'unsafe-inline'` via CSP.

**Live demo:** https://m2jean.github.io/ff-devtools-csp-repro/

## Steps to Reproduce

1. Open https://m2jean.github.io/ff-devtools-csp-repro/ in Firefox (153+) with DevTools **closed**.
2. Open DevTools (`F12` or `Ctrl+Shift+I`), switch to the **Debugger** panel, and select `(index)` under `m2jean.github.io/ff-devtools-csp-repro/` in the Sources tree.

## Expected Result

Debugger displays the HTML source of the page (as when `View Page Source` is used, or when DevTools was already open before navigation).

## Actual Result

- **Debugger:**
  ```
  Error loading this URI: targetFront.getSourceContentForResource failed: Error: Protocol error (Error): Could not load the source for https://m2jean.github.io/ff-devtools-csp-repro/.
  [Exception... "Failed to open input source 'https://m2jean.github.io/ff-devtools-csp-repro/'"  nsresult: "0x805e0006 (NS_ERROR_CONTENT_BLOCKED)"  location: "JS frame :: resource://devtools/shared/DevToolsUtils.js :: mainThreadFetch/< :: line 728"  data: yes]
  ```
- **Console:**
  ```
  Content-Security-Policy: The page’s settings blocked the loading of a resource (default-src) at https://m2jean.github.io/ff-devtools-csp-repro/ because it violates the following directive: “default-src 'none'”
  ```

## Root Cause Notes

- When DevTools was closed during initial HTML parsing, `HTMLSourcesCache` has no cached copy of the HTML source.
- Because the page has an inline `<script>`, Debugger creates an inline `SourceActor` (`_isInlineSource === true`) and fetches the HTML via `SourcesManager._fetchURLContents` &rarr; `DevToolsUtils.mainThreadFetch`.
- Since [bug 1758454](https://bugzilla.mozilla.org/show_bug.cgi?id=1758454) (Firefox 153), `_fetchURLContents` passes `window` to `mainThreadFetch`, causing `newChannelForURL` to set `channelOptions.loadingNode = window.document` with `Ci.nsIContentPolicy.TYPE_OTHER` (`isInDevToolsContext = true`).
- `CSPService::SubjectToCSP` does not exempt `isInDevToolsContext`, and `TYPE_OTHER` maps to `default-src`, so `default-src 'none'` blocks DevTools' internal source re-fetch.
- Note: Opening `index.html` over `file://` does **not** reproduce because `file:` carries `URI_IS_LOCAL_RESOURCE`, which `SubjectToCSP` exempts.
