# AFYTECH iLovePDF OCR Automation

## README.md

### Overview

Desktop app built with Python Tkinter + Playwright to automate OCR conversion on iLovePDF and download searchable PDF results.

### Features

* Bright modern UI
* Batch PDF processing
* Hidden/background browser automation
* Automatic download handling
* Output folder management
* Progress logs

### Requirements

* Python 3.10+
* Internet connection
* Chromium installed via Playwright

### Installation

```bash
pip install -r requirements.txt
playwright install chromium
```

### Run

```bash
python app.py
```

### Usage

1. Launch the app.
2. Click **Add PDF**.
3. Select one or more PDF files.
4. Click **Start OCR**.
5. Wait for processing.
6. Output files are saved in `Downloads/OCR_RESULT`.

### Project Structure

```text
project/
├── app.py
├── requirements.txt
└── README.md
```

### Notes

* Browser runs in headless mode (background).
* If website layout changes, selectors may need updates.
* Large files may take longer.

### Troubleshooting

**Playwright not found**

```bash
pip install playwright
playwright install chromium
```

**No output file**

* Check internet connection.
* Retry the file.
* Ensure the source PDF is valid.

### Disclaimer

Use responsibly and comply with third-party website terms.

---

## requirements.txt

```text
requests
ttkbootstrap
playwright
```

---

## Optional setup_windows.bat

```bat
pip install -r requirements.txt
playwright install chromium
pause
```

---

## Optional setup_mac_linux.sh

```bash
pip install -r requirements.txt
playwright install chromium
```
