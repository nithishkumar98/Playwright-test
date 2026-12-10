# Playwright report index sample

This directory is a static site sample with a landing page and one full Playwright report from the supplied ZIP:

- `index.html` lists the available report and links to it.
- `reports/2026-12-09-live-e2e/` contains the Playwright HTML report and its assets/attachments.
- `reports/2026-12-09-live-e2e/trace/` contains the Playwright trace viewer; its trace data is under that report's
  `data/` directory. Both are served from the same site.

The ZIP contains one report, so the index currently lists one entry. Each later run can be stored in a separate
`reports/<run-id>/` directory and added to the index. Automating that archive-and-index step can be added later.

## Publish with GitHub Pages

1. Extract the provided ZIP and upload its contents to the repository root, so `index.html` is at the root.
2. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
3. Open the site URL shown in the Pages settings after deployment completes.

The report and trace viewer will be served over HTTPS from the same Pages site. Review the report data and site
visibility before publishing: the full report includes traces and may contain environment URLs, test data, screenshots,
and source excerpts.

## Preview locally

Do not open `index.html` directly from disk (`file://`): the Playwright Trace Viewer requires HTTP(S). From the
repository root, run:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory playwright-report-sample
```

Then open `http://127.0.0.1:8765/`. Stop the server with `Ctrl+C`.
