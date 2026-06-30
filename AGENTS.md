# AGENTS.md

## Cursor Cloud specific instructions

### What this is
A single static website for "Sanjiv Vinod & Associates" (Chartered Accountants). The entire site is one self-contained `index.html` (inline CSS + a small inline `<script>` for the mobile nav toggle and smooth-scroll anchor links). `CNAME` configures the GitHub Pages custom domain (`sva-ca.com`). There is no build system, package manager, framework, or test suite.

### Running it (development)
Serve the repo root over HTTP and open `index.html`:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`. Do not just open the file via `file://` if you want fonts/anchors to behave like production; use the HTTP server.

### Notes
- No dependencies to install and nothing to build — the update script is effectively a no-op.
- There is no lint or automated test tooling in this repo.
- Edits to `index.html` are picked up on browser refresh (no hot reload).
