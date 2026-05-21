# Marketing Data Automation Platform

Automated programmatic advertising reporting system built using **Google Apps Script**, **Google Sheets**, and **Looker Studio**.

This project automates campaign data processing workflows by extracting daily CSV reports, transforming raw datasets, and updating centralized reporting dashboards automatically.

---

# 🚀 Overview

Marketing reporting workflows often involve repetitive manual tasks such as:

* Downloading campaign reports
* Cleaning CSV data
* Updating spreadsheets
* Preparing dashboards

This project eliminates those manual processes through an automated Google Workspace-based data pipeline.

---

# 🧠 System Architecture

```text
Google Ad Manager Reports
        ↓
CSV Files (Google Drive)
        ↓
Google Apps Script Automation
        ↓
Data Cleaning & Transformation
        ↓
Google Sheets Data Warehouse
        ↓
Looker Studio Dashboard
```

---

# ⚙️ Features

## Automated CSV Processing

* Detects the latest CSV report automatically
* Reads and parses campaign datasets
* Handles daily reporting workflows

## Data Transformation

* Date normalization
* Numeric formatting
* Missing value handling
* KPI-ready dataset generation

## Reporting Automation

* Automatically updates Google Sheets
* Refreshes centralized reporting datasets
* Tracks reporting execution status

## Automation Monitoring

* Timestamp logging
* Report status tracking
* Scheduled automation triggers

---

# 📊 Example Workflow

```text
1. Google Ad Manager exports daily campaign report
2. CSV file stored in Google Drive
3. Apps Script detects latest report
4. Data is cleaned and transformed
5. Google Sheets database updated
6. Dashboard automatically refreshed
```

---

# 🧪 Example Data Processing

The automation handles:

* Date conversion
* Number formatting
* CSV parsing
* Automated sheet updates

Example transformations:

```javascript
// Convert DD/MM/YYYY → YYYY-MM-DD
row[1] = `${year}-${month}-${day}`

// Remove thousand separators
Number(value.replace(/,/g, ''))
```

---

# 📁 Repository Structure

```text
marketing-data-automation-platform/

README.md

/src
  /automation
    gam_automate.gs

  /processing
    csv_parser.gs
    data_cleaner.gs
    transformer.gs

  /database
    sheet_writer.gs
    status_updater.gs

  /utils
    helpers.gs
    logger.gs

/docs
  architecture.md
  workflow.md

/examples
  sample_campaign_report.csv
```

---

# 📈 Business Impact

This automation system helps:

✅ Reduce manual reporting effort
✅ Eliminate repetitive spreadsheet workflows
✅ Improve reporting accuracy
✅ Deliver daily updated campaign insights
✅ Save operational time for marketing teams

---

# 💼 Use Cases

This project is suitable for:

* Programmatic advertising teams
* Digital marketing agencies
* Marketing analytics workflows
* Campaign performance monitoring
* Reporting automation systems

---

# 🧰 Tech Stack

| Category        | Tools              |
| --------------- | ------------------ |
| Automation      | Google Apps Script |
| Data Processing | Google Sheets      |
| Storage         | Google Drive       |
| Visualization   | Looker Studio      |
| Data Source     | CSV Reports        |

---

# 🔮 Future Improvements

Potential enhancements:

* API integration
* BigQuery support
* KPI alert system
* Slack notification automation
* Multi-client reporting support

---

# 📌 Positioning

This project demonstrates skills in:

* Marketing data automation
* ETL workflow design
* Google Workspace engineering
* Reporting system automation
* Data transformation pipelines

---

# 👨‍💻 Author

Built by a Marketing Data Automation Specialist focused on automating reporting workflows using Google Workspace technologies.
