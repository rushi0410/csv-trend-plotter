# Data Analyzer - User Guide

## What it is

One HTML file with two parts:

- **Part 1 - Trend Plotter** (charts of tag data)
- **Part 2 - History Data Viewer** (search and filter one or more CSV files like Excel)

Open the file in Chrome or Edge. It works offline. Your data stays on your computer.

## Part 1 - Trend Plotter

### 1. Load a file

- Open "Application History Data Import" in the left panel and click "Choose CSV file".
- Column 1 must be the timestamp. Every other column is one tag.
- Set "Tag-name row" (default 4) and "Values start row" (default 6).
- If you change these numbers, click "Load / Reload".

### 2. Change the timezone (optional)

- "File timezone": the timezone of the file, for example +0, UTC or IST.
- "Convert to": the timezone you want to see, for example +5:30, -5 or IST.
- You can pick from the list or type your own. Accepted: +5, -5:30, +05:30, 5.5, UTC, IST, EST.
- Times are shifted by the difference. You can set it before or after loading.
  Your zoom stays in place. Leave "Convert to" empty for no change.

### 3. Choose tags (left panel, "Tags")

- Tick a tag to show it. Untick to hide it.
- Use the search box to find tags. "Select all" / "Deselect all" work on the tags
  shown by the search.
- "Selected only" lists only the ticked tags. "Wrap names" shows long names in full.
- "Copy selected" copies the ticked tag names.
- Click the small colour box to change a line colour. "Reset colors" undoes it.
- Click a tag NAME to make its line thick (other lines fade). Click again to undo,
  or use "Clear highlight".

### 4. Choose a layout ("Layout & scale")

- Single Y axis: all tags share one axis.
- Dual Y axes: press L/R next to a tag to move it to the right axis. Use
  "Shift Displayed to Right/Left Axis" to move many tags at once.
- Multiple charts: one panel per chart.
    - "+ New chart" adds a chart. Type in its name box to rename it.
    - Tick the box to show or hide a chart. Use the search box to find charts.
    - Click a chart (or its panel) to make it active. The tag list then edits
      that chart.
    - Each chart has its own zoom, Y limits and right axis.
    - "Common time axis" makes all charts zoom and move together.
    - "reset" in a panel resets only that chart.
- When you change layout, your tag selection is kept.

### 5. Zoom and move

- Drag on a chart: zoom into that box.
- Mouse wheel: move along time.
- Ctrl + wheel: zoom in and out.
- Double-click: reset that chart. "Reset all" resets every chart.
- Hover over a line: see the exact value and time.
- To scroll the page, put the mouse over the Y-axis numbers.

### 6. Set scales by typing

- "X from / X to": time range. "Y min / Y max": left axis.
- "Right Y min / max": right axis. Leave a box empty for automatic.

### 7. Other controls

- "Theme" button: Auto, Light or Dark.
- Drag the thin bar at the right edge of the left panel to make it wider.
- Click a section title to fold it.

## Part 2 - History Data Viewer

Click "History Data Viewer" at the top of the chart, or scroll down.
Use "Back to Trend Plotter" to return.

### 1. Open one or more CSV files

- The page starts with one viewer. Click "+ Add CSV viewer" to add more
  (for example, one for alarms and one for events).
- "Arrange": "Side by side" splits the page into one pane per viewer.
  "Stacked" puts them one below the other.
- Click the viewer name ("CSV 1") to rename it. "Remove" closes a viewer.
- Every viewer has all the options below, and they work separately.

### 2. Load a file

- Click "Choose another CSV".
- "Header row": the row used as column names (default 1).
- "Data starts at row": the first row of values (default 2).
- Example: row 1 tag names, row 2 descriptions, row 3 units, values from row 4.
  Set Header row = 2 and Data starts at row = 4.
- Click "Load / Reload" after changing the numbers.

### 3. Change the timezone (optional)

- Use "File timezone" and "Convert to" in each viewer, as in Part 1.
- Column 1 is converted. It is shown as YYYY-MM-DD HH:MM:SS.
- Filters, the time range and the export all use the converted time.
- This lets you compare two files that were saved in different timezones.

### 4. Filter rows (like Excel)

- Type in the box under any column name. Rows that do not match are hidden.
  Filters on several columns work together.
- Special starts: `=abc` exact match, `!abc` does not contain, `=` blank cells,
  `!` non-blank cells.
- Numbers: `>5`  `<5`  `>=5`  `<=5`.
- Number ranges: `>5 <10` (between 5 and 10), `>=5 <=10`, or `5..10` (same as
  5 to 10, both ends included). Use `|` for either/or, for example `<2 | >8`.
- "Search all columns" looks in every column.
- "Time from / Time to" filter by column 1 (type them in the converted time).
- "Clear filters" removes all filters.

### 5. Choose columns

- Open "Columns". Tick or untick columns. Column 1 (time) is always shown.
- Search column names, then use "Only matching", "Show matching",
  "Hide matching" or "Show all".

### 6. Change how the table looks

- Drag the right edge of a column name to resize. Double-click it to fit.
- "All columns width", "Fit columns", "Reset widths" change all columns.
- "Row height" lets long text wrap.
- Drag the table's bottom-right corner to make it taller.
- Click a row to see all its columns in full above the table.

### 7. Export

- "Download filtered CSV" saves the filtered rows.
- All rows above the first data row (names, descriptions, units) are kept, so the
  file layout stays the same.
- "Export only the visible columns": keeps only the columns you chose.

## Save and continue later (session)

Use the "Session" section in the left panel.

1. Type a "Session name".
2. Click "Save session". A file named `<session name>.json` is created.
3. Next time, click "Load session" and pick that file. Charts, tags, colours, zoom,
   timezones, all viewers with their filters and hidden columns come back.
4. Save again with the same name. Click Yes when asked to replace the file
   (Chrome and Edge). In other browsers, turn on "Ask where to save each file".
5. "Include CSV data in the session file":
   - On: no need to choose the CSV files again, but the file is bigger.
   - Off: small file. After loading it, choose the same CSV files again.

## Tips

- A "Loading..." box means the tool is busy. Wait until it disappears.
- For very large files the table filters in the background. The status line shows
  the progress.
- Use Chrome or Edge for the best results.
