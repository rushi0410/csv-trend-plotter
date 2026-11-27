# CSV Trend Plotter & History Data Viewer

A single HTML file for looking at process-historian exports. Plot many tags on interactive trend charts, and filter alarm / event / history CSV files like a spreadsheet. It runs entirely in your browser, works offline, and your data never leaves your computer.

![Trend Plotter](docs/trend-plotter.png)

## Features

**Trend Plotter**
- Load a CSV where column 1 is the timestamp and every other column is a tag
- Single Y axis, dual Y axes (move any tag to the right axis), or multiple charts with their own zoom and limits
- "Common time axis" to zoom and pan all charts together
- Drag to zoom, wheel to pan, Ctrl + wheel to zoom, hover for exact values
- Timezone conversion (for example file in UTC, view in IST)
- Tag search, select / deselect, per-tag colours, click a tag name to highlight its line
- Type exact X and Y limits
- Light, dark or automatic theme
- Save a session to a `.json` file and continue later

**History Data Viewer**
- Open several CSV files side by side or stacked, each with its own settings
- Excel-style filters under every column (`>5 <10`, `5..10`, `=abc`, `!abc`, blanks, either/or with `|`)
- Time-range filter, column picker, resizable columns, row-detail view
- Download the filtered rows (optionally only the visible columns) as a CSV that keeps your header rows

![History Data Viewer](docs/history-viewer.png)

## Quick start

Pick one:

1. **Use it online:** https://YOUR-USERNAME.github.io/csv-trend-plotter/
2. **Download it:** get `csv-trend-plotter.html` from the [latest release](../../releases/latest) and double-click it
3. **Clone the repo** and open `index.html`

Use **Chrome or Edge** for the best results.

### Try it with the sample data

1. Open the tool and expand **Application History Data Import**.
2. Choose `examples/sample-history.csv` (tag names are on row 4 and values start on row 6, which are the defaults).
3. Tick some tags in the **Tags** list.
4. Click **History Data Viewer** at the top of the chart and open `examples/sample-alarms.csv` (header on row 1, data from row 2).

The sample files contain synthetic data only.

## Input format

| Setting | Default | Meaning |
| --- | --- | --- |
| Trend Plotter: Tag-name row | 4 | Row that holds the tag names |
| Trend Plotter: Values start row | 6 | First row of data |
| History Data Viewer: Header row | 1 | Row used as column names |
| History Data Viewer: Data starts at row | 2 | First row of data |

- Column 1 is the timestamp. Day-first dates such as `31-12-2026 23:59:59` or `31/12/2026 23:59` are read as day/month/year; ISO dates such as `2026-12-31 23:59:59` also work.
- The delimiter (comma, semicolon or tab) is detected automatically. `.csv`, `.tsv` and `.txt` files are accepted.
- Change the row numbers, then click **Load / Reload**.

## Documentation

The full step-by-step guide is in [docs/USER_GUIDE.md](docs/USER_GUIDE.md).

## Privacy

The page makes no network requests: all code is inline in `index.html`, and files you open are read locally by your browser. Saved sessions are plain `.json` files on your disk. With "Include CSV data in the session file" switched on, the session file contains your data, so treat it like the original CSV.

## Browser support

Chrome and Edge are recommended. Saving a session over an existing file uses a Chrome / Edge feature; in other browsers turn on "Ask where to save each file".

## Development

The tool is one file, so there is no build step.

```bash
git clone https://github.com/YOUR-USERNAME/csv-trend-plotter.git
cd csv-trend-plotter
python scripts/check_syntax.py   # syntax-checks the inline JavaScript (needs Node.js)
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and how releases are made.

## License

[MIT](LICENSE) © 2026 Rushikesh Amale
