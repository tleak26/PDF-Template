# PDF Template Generator

A Python project to **automatically generate PDF templates** from a CSV file. Each topic from the CSV is turned into a separate section in the PDF, with custom headers, footers, and lined pages for notes.

---

## Features

- Reads topics and page counts from a CSV file (`topics.csv`).
- Automatically creates a PDF (`output.pdf`) with:
  - Topic headers
  - Footer with the topic name
  - Lined pages for note-taking
- Supports multi-page topics.
- Fully customizable for any course or training material.

---

## Project Structure

.
├── main.py # Main script to generate PDF
├── topics.csv # CSV file containing topics and page numbers
├── output.pdf # Generated PDF (created after running main.py)
├── README.md

---

## Requirements

- Python 3.7+
- [fpdf](https://pypi.org/project/fpdf/) (for PDF generation)
- [pandas](https://pypi.org/project/pandas/) (for CSV reading)

Install dependencies with:

```bash
pip install fpdf pandas

Usage

Make sure topics.csv is in the same directory as main.py.
Modify topics.csv if you want to change topics or page counts.
Run the script:

python main.py

The generated PDF will be saved as output.pdf in the same folder.
Open output.pdf to view the formatted topics with lined pages.

CSV Format

The topics.csv file must have the following columns:

Order	Topic	Pages
1	Variables	2
2	Lists	3
…	…	…

Order: The order in which topics appear in the PDF.
Topic: The title of the topic.
Pages: Number of pages for that topic (including the first page with header).

How It Works

main.py reads topics.csv using pandas.

For each topic:
Adds a new page with the topic header.
Draws horizontal lines for note-taking.
Adds a footer with the topic name.
Repeats the process for the number of pages specified.

Outputs a single PDF named output.pdf.

Example

If topics.csv contains:

Order,Topic,Pages
1,Variables,2
2,Lists,3

The generated PDF will contain:

Pages 1–2: "Variables" with lined pages and footer.
Pages 3–5: "Lists" with lined pages and footer.

