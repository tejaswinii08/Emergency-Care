# 🏥 Emergency Care – Hospital Emergency Triage System

## 📌 Project Overview

Emergency Care is a healthcare-based application designed to support hospital emergency departments by organizing patient information and assisting in emergency triage.

The system uses patient details, severity levels, waiting times, and bed requirements to help identify patients who need immediate medical attention.

The project aims to improve emergency department management, reduce waiting time, and support efficient allocation of hospital resources.

## 🎯 Objectives

- Manage patient emergency information.
- Identify patients based on their severity levels.
- Monitor patient waiting times.
- Track hospital bed requirements.
- Support efficient emergency patient management.
- Improve organization and prioritization in emergency departments.

## 🛠️ Technologies Used

- **R Programming** – Data processing and analysis.
- **Shiny** – Interactive dashboard development.
- **ggplot2** – Data visualization.
- **dplyr** – Data manipulation.
- **readr** – CSV data importing.

## ✨ Key Features

- **Patient Management:** Maintain patient emergency details.
- **Severity Classification:** Organize patients according to emergency severity.
- **Waiting Time Analysis:** Monitor patient waiting times.
- **Bed Requirement Tracking:** Identify patients requiring hospital beds.
- **Emergency Statistics:** Display important patient-related statistics.
- **Data Visualization:** Present emergency information through charts and graphs.
- **Interactive Dashboard:** Provide a simple and user-friendly interface.

## 🚑 Patient Dataset Details

The project uses patient information stored in a CSV dataset.

| Column | Description |
|---|---|
| Patient_ID | Unique patient identification |
| Severity | Emergency severity level |
| Waiting_Time | Patient waiting time |
| Bed_Required | Indicates whether a bed is required |

### Sample Dataset

| Patient_ID | Severity | Waiting_Time | Bed_Required |
|---|---|---:|---|
| P001 | High | 10 | Yes |
| P002 | Medium | 25 | No |
| P003 | Low | 40 | No |
| P004 | High | 5 | Yes |
| P005 | Medium | 15 | Yes |

*Sample data is for demonstration purposes only.*

## 📁 Project Structure

```text
Emergency-Care/
│
├── app.R
├── emergency_data.csv
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Install R and RStudio

Download and install R and RStudio.

### Step 2: Install Required Packages

Run the following commands in RStudio:

```r
install.packages("shiny")
install.packages("ggplot2")
install.packages("dplyr")
install.packages("readr")
```

### Step 3: Download the Project

Clone or download this repository from GitHub.

### Step 4: Run the Application

Open the project folder in RStudio and execute:

```r
shiny::runApp()
```

The application will open in your default web browser.

## 🌍 Applications

- Hospital emergency departments.
- Patient waiting time analysis.
- Emergency resource management.
- Hospital bed requirement monitoring.
- Healthcare data analysis.

## 🔮 Future Enhancements

- AI-based emergency severity prediction.
- Real-time patient monitoring.
- Hospital bed availability tracking.
- Emergency notification system.
- Integration with hospital management systems.
- Predictive analysis of emergency patient arrivals.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. It is not a replacement for professional medical judgment or clinical triage protocols.

## 👩‍💻 Developer

**Tejaswini B**

B.Tech – Artificial Intelligence and Data Science

## 📜 License

This project is developed for educational and academic purposes.
