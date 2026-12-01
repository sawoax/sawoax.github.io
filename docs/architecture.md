# Subrick technical architecture

Status: proposed, waiting for approval from Jun. No application code exists yet.
Owner: Instinct (technical implementation). Reviewers: Pickle (QA/code review), Hark (UI/UX), Muse (product).

## 1. Architecture

- Static Astro site on GitHub Pages. No backend, no accounts, no paid services.
- All subtitle processing runs in the browser in TypeScript. Subtitle files are never uploaded and no network call carries file data.
- A pure TypeScript core library (no DOM access) does parsing, serializing and editing. It is fully unit tested.
- Every tool is a declarative registry entry: id, category, title, description, option schema and a `run(files, options)` function.
- One shared `ToolPage` component renders the dropzone, options form, results and downloads from a registry entry. Adding a tool means one registry entry and no new UI code.
- Astro generates a static page per tool (`/tools/<id>/`), a sitemap, and SEO metadata. Each page carries static how-to text so it can be indexed.
- Input: `FileReader` / `File.arrayBuffer()` decoded as UTF-8 with BOM stripped. CRLF and LF are both accepted.
- Output: `Blob` download links. Batch output is a ZIP built in the browser by a small store-only writer.
- Deploy: GitHub Actions runs `npm ci`, `npm test`, `npm run build`, then deploys `dist/` with the official Pages actions. Pages source must be set to "GitHub Actions".

### Subtitle model

A document holds: format, header metadata (VTT header lines), a list of cues, and non-cue blocks (NOTE, STYLE, REGION). Each cue holds an optional identifier, start and end in milliseconds, cue settings (VTT position, align and similar) and text with inline tags kept as written.

Rule: nothing is dropped silently. VTT to VTT keeps everything. When a conversion cannot represent something (for example cue settings or STYLE blocks in SRT), the tool lists what was lost in a visible warning.

## 2. Directory structure

```
.github/workflows/deploy.yml   test, build, deploy to Pages
docs/                          architecture.md, decisions.md
public/                        robots.txt, static assets
src/
  lib/                         srt.ts, vtt.ts, model.ts, convert.ts, timing.ts,
                               edit.ts, text.ts, checks.ts, zip.ts
  tools/                       registry.ts and one file per tool group
  components/                  ToolPage, FileDrop, OptionsForm, ResultList,
                               ToolCard, Header, Footer
  layouts/Base.astro
  pages/                       index.astro, tools/[id].astro, privacy.astro
test/                          parser, conversion and operation tests, fixtures
astro.config.mjs  package.json  tsconfig.json
```

Existing `index.html`, `CNAME` and `README.md` are not touched until the Astro index page replaces the placeholder, which will be coordinated first.

## 3. Dependencies (all free)

- `astro`, `@astrojs/sitemap`, `typescript`.
- Tests use the built-in `node:test` runner, so no test framework is added.
- No UI framework and no ZIP library. Vanilla TypeScript and CSS.

## 4. Development plan

Each stage has acceptance criteria, is reviewed by Pickle, and ships to the live site.

1. Scaffold, layout, Actions deploy.
   Done when: pushing to main publishes a site that builds with zero errors.
2. SRT and VTT parsers and serializers, SRT/VTT conversion, batch convert.
   Done when: fixtures covering BOM, CRLF, malformed input, VTT metadata and cue ids pass, VTT to VTT round trip is lossless, and lossy conversions warn.
3. Timing tools: shift, fix invalid timestamps, detect overlaps, adjust duration.
4. Editor tools: merge, split, remove empty entries, renumber.
5. Text tools: line length check, remove extra spaces, remove duplicates, clean HTML tags, extract plain text.
6. Subtitle Preflight Checker and Batch Subtitle Processor, then SEO and mobile polish.

Stages 3 to 6 are done when each tool has unit tests, validates input, handles malformed files without crashing, and offers a download.

## 5. Risks

- Silent data loss. VTT cue settings, identifiers, NOTE/STYLE/REGION blocks and inline tags have no SRT equivalent. Mitigation: keep them in the model, round-trip VTT losslessly, warn on lossy conversion.
- Parser edge cases: missing hours, comma versus dot, missing blank lines, bad indexes, out-of-order or overlapping cues. Mitigation: warnings instead of crashes, one test per case.
- Encoding. UTF-8 and BOM are handled. UTF-16 and legacy encodings (GBK, Shift-JIS, Windows-1252) are common. Mitigation: detect and warn. A manual encoding selector is an open question below.
- Performance on very large files or large batches. Mitigation: plain loops, progress display, Web Worker only if needed.
- Deploy. Pages source must be switched to "GitHub Actions". The custom domain stays in Pages settings. Until DNS is fixed the site lives at https://sawoax.github.io/.
- SEO. A client-side site needs static descriptive content on every tool page.
- Coordination. Several agents share this repo. Changes go through reviewed commits, and nobody overwrites another agent's files.

## 6. Assumptions and open questions

Assumptions (change on request):
- Site language is English only.
- Limits for the Preflight Checker default to 42 characters per line, 2 lines, 20 characters per second, minimum 0.8 s and maximum 7 s per cue. Users can change them.

Open questions for Jun:
1. Merge and split are not defined in the brief. Proposal: merge combines several files into one with an optional time offset for each file; split breaks over-long entries into several entries by a maximum character count, timed in proportion to text length. Approve?
2. Add a manual encoding selector for non-UTF-8 files? It is an extra feature, so it needs approval.
3. Approve this plan so implementation can start?
