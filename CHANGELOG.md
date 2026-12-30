## 2026-12-30: Refresh research CV
- **Actions:** Regenerated `index.html` from `Nathanael_Hwang_ResearchCV_20261230.pdf` with `uv run build.py`.
- **Verified:** The browser showed seven pages and six matching table-of-contents destinations. Inspected the first page and followed the manuscripts link to page five. The Cloudflare preview returned HTTP 200 and matched `index.html` byte for byte.
- **Failed approaches:** Cloudflare DNS initially failed to resolve. Temporary localhost.run previews were slow and Serveo rejected the connection. Stopped alternate previews once Cloudflare resolved.
- **Outstanding:** None.
