# KPI Report & Chart Generator

A small Python script that turns KPI values into a chart and a PDF report.

I made it to practise taking structured data and producing something that is easier to read and share.

## What it does

- Takes KPI values and chart data from Python structures.
- Generates a bar chart with Matplotlib.
- Builds a PDF report with a formatted KPI table using ReportLab.
- Removes the temporary chart image after the PDF is created.

## Requirements

- Python 3
- Matplotlib
- ReportLab

Install the libraries:

```bash
pip install matplotlib==3.8.4 reportlab==4.1.0
```

## Run

The repository is a small script project. Check the Python file for the current input structure and run it with:

```bash
python main.py
```

If the script filename or input structure changes, update this section to match the current code.

## What I wanted to practise

Working with Python dictionaries, generating charts, laying out PDF content, and managing temporary files.

This is a basic report-generation utility, not a full business intelligence platform.
