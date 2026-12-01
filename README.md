# Excel-to-HTML-Table-with-Search-Box-and-Lazy-Loading

A static page that loads an Excel file in the browser and shows it as a searchable HTML table with incremental loading.

## Overview

The page downloads an Excel workbook, converts the first sheet to rows with SheetJS and renders it as an HTML table. Rows are added in batches as loading proceeds, with a progress bar, and a search box filters the visible rows.

## Features

- Reads the first worksheet of an `.xlsx` file in the browser using SheetJS.
- Renders the table in batches (50 rows first, then more on a timer) with a progress bar.
- Search box that filters table rows as you type.
- Two variants: `index.html` (light) and `index-dark-fast.html` (dark theme, Halfmoon styling).

## Tech stack

- HTML, CSS, vanilla JavaScript
- [SheetJS (xlsx)](https://sheetjs.com/) loaded from a CDN

## Getting started

1. Put your Excel file next to the HTML file and name it `EXCEL.XLSX` (or change the `url` constant in the script).
2. Serve the folder over HTTP, for example `python -m http.server`, and open `http://localhost:8000/index.html`. Opening the file directly with `file://` will not work because the workbook is fetched with XMLHttpRequest.

## Project structure

```
index.html            Light version
index-dark-fast.html  Dark version
```

## Notes

This is an early project from 2023, kept here for reference. The page header contains a "Developed by" credit line that you may want to edit.
