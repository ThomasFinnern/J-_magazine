# CLAUDE.md

Articles in preparation for the Joomla Community Magazine. The magazine's formatting rules are in `readme.md`.

# Open work: review of `articles/WebServicesApi_GeneralIntrodiction.htm`

Review of 2026-12-11 against the rules in `readme.md`. Nothing has been changed in the article yet.
Next step: make a cleaned copy (e.g. `articles/WebServicesApi_GeneralIntroduction.htm`) with points 1–4 applied,
with placeholders for the screenshots and the conclusion text, and export the SVG icon as a PNG.

## 1. Must change (the filter will remove or break it)

- [ ] **Inline SVG title icon (lines 1–55):** embedded SVGs aren't allowed. Export it from the Inkscape source as a PNG/WebP and send it as a separate image with alt text (or use it as the intro image).
- [ ] **Swagger UI block (lines ~445–540):** 47 styled `<div>`s and 100+ styled `<span>`s imitating the Swagger UI. Replace with **screenshots** of the Joomla!Labs API Explorer (endpoint list and the opened POST endpoint). This also covers the "add screenshots" rule.
- [x] **Inline styles everywhere:** removed all `style`, `class` and `dir="ltr"` attributes outside the SVG (done 2026-12-11, in place in the original file; the SVG keeps its styles until it is replaced by an image). Exception: the `<pre>` code blocks keep their styling, which the magazine allows (restored 2026-12-11).
- ~~**Code blocks:** plain `<pre><code>…</code></pre>`~~ Not needed: styled `<pre>` blocks are allowed, keep `<pre style=…><span style=…><strong>` as is.

## 2. Heading levels (rules: H2 for body headings, H3 for subheadings)

| Now | Should be |
|---|---|
| H2 "Web Services API:" + SVG | Remove; the title goes in the article's title field |
| H3 (main sections) | H2 |
| H4 / H5 | H3 |
| H6 "Pagination" | Bold paragraph or drop it |

- [x] Remap the heading levels as above (done 2026-12-11; title H2 removed, the SVG below it is still in place).
- [x] Remove the empty `<h5> </h5>` (line 219).
- [x] Remove trailing colons in headings ("Calling an Endpoint:", "Non-CRUD endpoints:").

## 3. Missing required parts

- [ ] **Read more separator:** missing. Put it after the two intro paragraphs (~84 words, within 25–100). The heading "General introduction…" can then go.
- [ ] **Conclusion:** missing; the article ends with the link list. Add a short "Conclusion" section before the links: what the reader can now do (build URLs, use filters/pagination, read links/meta, call the API with curl) and where to go next.

## 4. Content and correctness

- [ ] **Inconsistent filter name:** line ~133 uses `filter[catid]=2`; everywhere else `filter[category]`, which is the one that works for articles.
- [ ] **Local links that won't work for readers:**
  - "API Explorer (Swagger)" link points to `http://127.0.0.1/api_6x/administrator/…` (also has `class="flex-grow-1"`). Replace with plain text, e.g. *System → Help → API Explorer (Swagger)*.
  - Example responses mix `127.0.0.1/joommanual/…` and `127.0.0.1/api_6x/…`. Use `https://example.com/…` everywhere.
- [ ] **API token:** examples use `X-Joomla-Token: YOUR_API_TOKEN`, but the article never says where the token comes from. Add 1–2 sentences (plugin "API Authentication – Web Services Joomla Token" and the token tab in the user's profile), ideally with a screenshot.
- [ ] **Version mention:** "Joomla 4/5 Web Services API" → "Joomla 4 and later" (links refer to 6.2).
- [ ] **Typos and wording:**
  - `l<strong>inks:</strong>` → `<strong>links:</strong>`
  - "For more detailed list" → "For a more detailed list"
  - "Delete: Delete article by ID" → "Delete article by ID"; write GET/POST/PATCH/DELETE consistently
  - "Lists content items of the article" → "Returns the selected article"
  - "Others" + list (media, custom fields) is an incomplete sentence → e.g. "Other endpoints are not tied to a single table, for example:"
  - `?filter[tag][]=3&…&filter[tag]` ends with an incomplete `filter[tag]`
  - File name typo: "Introdiction" → "Introduction"
- [ ] **Marc Dechèvre link:** use the clean URL instead of `component/content/article/…?Itemid=&catid=82`.

## 5. Optional

- [ ] **Tables:** not listed in the rules, but simple unstyled tables usually survive; ask the editor if unsure. Drop `border="0"`, `<colgroup>` and `align` attributes.
- [ ] **Length:** the article is long. The curl section ("Using curl…" and "Spaces in curl URLs") could become a follow-up article if the editor wants it shorter.
