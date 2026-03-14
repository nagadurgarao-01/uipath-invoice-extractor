# UiPath Invoice Extraction Automation

## Overview

This project is a **UiPath Robotic Process Automation (RPA)** workflow that automatically processes invoice PDF files, extracts important information, and stores the extracted data in an Excel file.

The automation reads multiple invoices, extracts text from the PDFs, identifies key fields using patterns, and writes the structured data into an Excel sheet for easy analysis.

---

## Features

* Automated processing of multiple invoice PDFs
* Text extraction from invoice documents
* Data parsing using pattern matching (Regex)
* Structured output stored in Excel
* Batch processing of large invoice datasets

---

## Project Structure

```
PdfAutomachine/
│
├── Main.xaml                # Main workflow
├── WriteinExcel.xaml        # Workflow for writing data into Excel
├── project.json             # UiPath project configuration
├── Sample/                  # Sample invoice PDF files
├── extarcted/               # Extracted text files from invoices
├── Output.xlsx              # Final structured output
```

---

## Workflow Process

1. The automation reads invoice PDF files from the **Sample** folder.
2. The text content of each PDF is extracted and saved into the **extarcted** folder.
3. Relevant fields such as:

   * File Name
   * Bill Address
   * Discount
   * Total
   * Date
     are identified using pattern matching.
4. The extracted data is stored into **Output.xlsx**.

---

## Technologies Used

* UiPath Studio
* Robotic Process Automation (RPA)
* Regular Expressions (Regex)
* Excel Automation
* PDF Text Extraction

---

## Requirements

Before running the project, ensure the following:

* UiPath Studio installed
* Required UiPath packages installed
* Access to sample invoice PDFs
* Excel installed on the system

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/nagadurgarao-01/uipath-invoice-extractor.git
```

2. Open the project in **UiPath Studio**.

3. Run the **Main.xaml** workflow.

4. The extracted data will be written to **Output.xlsx**.

---

## Example Output

| File_Name | Bill_Address  | Discount | Total | Date        |
| --------- | ------------- | -------- | ----- | ----------- |
| invoice_Aaron Bergman_36258.pdf | Aaron Bergman | 9.74     | 50.10 | Mar 06 2012 |

---

## Use Cases

* Invoice data processing
* Financial document automation
* Data extraction from PDFs
* Back-office automation

---

## Future Improvements

* Intelligent Document Processing (IDP)
* OCR support for scanned invoices
* Database integration
* Automated validation of invoice data
* Correction of the text extraction directory name (`extarcted` to `extracted`)

---

## Author

**Kothem Naga Durga Rao**

GitHub: https://github.com/nagadurgarao-01

---

## License

This project is open-source and available for learning and research purposes.
