# Excel to Graph

A Python script that reads an Excel workbook and creates charts from its data.

I made it to make the first step of exploring a spreadsheet quicker: instead of manually creating each chart, run the script and get a set of visualisations.

## What it does

- Reads `.xlsx` files.
- Looks for numeric, date, and categorical columns.
- Creates bar, line, scatter, histogram, and correlation charts.
- Saves the charts as PNG files.
- Can show charts in popup windows on Windows.

## Install

```bash
git clone https://github.com/tarhouni-hamza/excel-to-graph.git
cd excel-to-graph
pip install -r requirements.txt
```

## Run

```bash
python datagraph.py "your_file.xlsx"
```

You can pass a sheet name:

```bash
python datagraph.py "your_file.xlsx" "Sheet1"
```

Or a sheet index:

```bash
python datagraph.py "your_file.xlsx" 0
```

## Output

The script can create files such as:

- `graph_bar.png`
- `graph_line.png`
- `graph_scatter.png`
- `graph_hist.png`
- `graph_corr.png`

## What I was practising

Reading structured data from Excel, checking column types, choosing visualisations, and saving useful outputs with Python.

The current implementation uses Matplotlib's `TkAgg` backend for popup windows on Windows.
