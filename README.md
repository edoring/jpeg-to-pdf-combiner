# 📄 JPEG to Single PDF Combiner

A Python script for combining sequential JPEG images into a single PDF.

This tool is designed for archival, digitization, scanning, preservation, and researcher access workflows where individual image files need to be combined into one readable PDF.

---

## ✨ Features

* Combines JPEG files into one PDF

* Supports `.jpg` and `.jpeg` files

* Sorts files by the final number in each filename

* Works with different filename styles, including:

  * `KIC Image 0001.jpg`
  * `KIC Image 0002.jpg`
  * `scan-0001.jpg`
  * `page0001.jpg`
  * `Petition for Referendum_0001.jpg`
  * `0001.jpg`

* Checks for missing sequence numbers

* Warns about duplicate sequence numbers

* Creates a manifest listing the image order used in the PDF

* Creates a log file documenting included, skipped, missing, and duplicate files

* Does **not** move, rename, delete, or alter the original JPEG files

* Pauses before closing so errors can be read

---

## 🧰 Requirements

* Windows computer
* Python
* PowerShell or Command Prompt
* JPEG files stored in one folder
* Permission to write to the selected output location

This script also requires the following Python packages:

```powershell
python -m pip install img2pdf tqdm
```

---

## 📁 What the Script Does

The script asks for:

1. The folder containing the JPEG files
2. The desired output PDF path

It then:

1. Scans the selected folder for `.jpg` and `.jpeg` files
2. Finds the final number in each filename
3. Sorts the files in numerical order
4. Checks for missing sequence numbers
5. Checks for duplicate sequence numbers
6. Creates a manifest file
7. Combines the JPEGs into one PDF
8. Creates a log file

---

## 🔢 Filename Sorting

The script sorts files by the **last number in the filename**.

For example, these files:

```text
KIC Image 0001.jpg
KIC Image 0002.jpg
KIC Image 0003.jpg
```

will be combined in this order:

```text
0001
0002
0003
```

This also means the script can handle filenames such as:

```text
scan-001.jpg
scan-002.jpg
scan-003.jpg
```

or:

```text
page0001.jpg
page0002.jpg
page0003.jpg
```

The filenames do **not** need to have an underscore before the number.

---

## ⚠️ Important Notes

The script only looks at files in the folder you select. It does not search subfolders.

The script expects each JPEG filename to contain a sequence number. Files without numbers are skipped and listed in the log file.

If duplicate numbers are found, the script will warn you. The PDF can still be created, but duplicate numbers should usually be reviewed before relying on the final PDF.

For example, these would be treated as duplicates because they both end in `0001`:

```text
KIC Image 0001.jpg
scan_0001.jpg
```

---

## ▶️ How to Use

1. Save the script as:

```text
jpeg_to_pdf_combiner.py
```

2. Open PowerShell.

3. Run the script:

```powershell
python "C:\path\to\jpeg_to_pdf_combiner.py"
```

4. When prompted, paste the folder path containing the JPEGs.

Example:

```text
C:\Users\YourName\Desktop\Scans
```

5. When prompted, paste the desired output PDF path.

Example:

```text
C:\Users\YourName\Desktop\Combined Scans.pdf
```

6. The script will create the PDF and supporting files.

---

## 📤 Output Files

If the output PDF is named:

```text
Combined Scans.pdf
```

the script will also create:

```text
Combined Scans.log.txt
Combined Scans.manifest.txt
```

### PDF

The final combined PDF.

### Log File

Documents what the script did, including:

* Included files
* Skipped files
* Missing sequence numbers
* Duplicate sequence numbers
* Final output location

### Manifest File

A tab-separated list showing the exact order of files used in the PDF.

Example:

```text
sequence_number	filename
0001	KIC Image 0001.jpg
0002	KIC Image 0002.jpg
0003	KIC Image 0003.jpg
```

---

## ✅ Example

Input folder:

```text
C:\Users\YourName\Desktop\KIC Images
```

Files in folder:

```text
KIC Image 0001.jpg
KIC Image 0002.jpg
KIC Image 0003.jpg
KIC Image 0004.jpg
```

Output PDF path:

```text
C:\Users\YourName\Desktop\KIC Combined.pdf
```

Created files:

```text
KIC Combined.pdf
KIC Combined.log.txt
KIC Combined.manifest.txt
```

---

## 🛟 Troubleshooting

### The window opens and immediately closes

Run the script from PowerShell instead of double-clicking it:

```powershell
python "C:\path\to\jpeg_to_pdf_combiner.py"
```

This version of the script should also pause before closing so errors can be read.

---

### It says `img2pdf` is not installed

Run:

```powershell
python -m pip install img2pdf
```

---

### It says `tqdm` is not installed

Run:

```powershell
python -m pip install tqdm
```

---

### It says no valid JPEG files were found

Check that:

* The files are `.jpg` or `.jpeg`
* The files are directly inside the selected folder
* The filenames contain numbers

Example valid filenames:

```text
KIC Image 0001.jpg
KIC Image 0002.jpg
```

---

### It reports missing numbers

This means the script detected a gap in the sequence.

For example:

```text
KIC Image 0001.jpg
KIC Image 0002.jpg
KIC Image 0004.jpg
```

The script would report:

```text
Missing numbers: 0003
```

---

### It reports duplicate numbers

This means more than one file had the same final sequence number.

For example:

```text
KIC Image 0001.jpg
scan_0001.jpg
```

Both would be treated as sequence number `0001`.

---

## 🔒 Safety

This script does **not**:

* Delete files
* Move files
* Rename files
* Edit the original JPEGs

It only reads the JPEG files and creates a new PDF, log file, and manifest file.

---

## 📌 Best Use Cases

This script is useful for:

* Scanned archival materials
* Researcher request PDFs
* Digitized folders
* KIC scanner image exports
* Preservation review copies
* Combining sequential page images
* Creating access PDFs from image files

---

## 📄 License

Use or modify as needed for archival, research, and digitization workflows.
