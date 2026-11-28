💊 Medicine Expiry Optimizer

Smart Hospital Inventory Management & AI-Powered Medicine Stock Optimization

Medicine Expiry Optimizer is a Python-based application designed to improve hospital medicine inventory management by monitoring medicine expiry dates, tracking stock availability, identifying low-stock medicines, and supporting inventory optimization through the QpiAI API.

The project aims to help hospitals manage their medicine inventory more efficiently, reduce potential medicine wastage caused by expiry, and make better inventory-related decisions.

---

📌 Table of Contents

1. Project Overview
2. Problem Statement
3. Objectives
4. Key Features
5. Application Workflow
6. AI-Powered Optimization Using QpiAI
7. Technology Stack
8. Project Structure
9. Dataset Description
10. Installation and Setup
11. API Configuration
12. Running the Application
13. Expected Outcomes
14. Future Enhancements
15. Contributors

---

1. Project Overview

Hospitals maintain large inventories of medicines with different batch numbers, quantities, storage requirements, and expiry dates.

Managing these records manually can make it difficult to identify medicines approaching expiry, maintain adequate stock levels, and make effective inventory decisions.

Medicine Expiry Optimizer addresses these challenges through a centralized inventory management application.

It combines Python-based inventory processing with an external QpiAI API integration to support intelligent inventory optimization.

2. Problem Statement

Traditional medicine inventory management can face several challenges:

- Medicines may expire before being utilized.
- Hospitals may experience shortages of essential medicines.
- Excess inventory can increase storage costs and potential wastage.
- Manual inventory monitoring can be time-consuming.
- Identifying medicines requiring immediate attention can be difficult.
- Inventory decisions may not effectively account for expiry dates and stock requirements.

Our application aims to address these challenges through structured inventory monitoring and AI-assisted optimization.

3. Project Objectives

- Monitor medicine expiry dates and batch information.
- Maintain organized hospital inventory records.
- Identify medicines approaching their expiry dates.
- Monitor available stock against minimum stock requirements.
- Support inventory optimization using QpiAI API integration.
- Reduce avoidable medicine wastage.
- Improve inventory visibility and decision-making.

4. Key Features

4.1 Medicine Inventory Management

- Maintain medicine records across hospitals.
- Track medicine names and batch IDs.
- Monitor available stock quantities.
- Maintain storage and location information.

4.2 Expiry Date Monitoring

- Track individual medicine batch expiry dates.
- Identify medicines approaching expiry.
- Support expiry-based inventory monitoring.

4.3 Stock Level Monitoring

- Compare current stock against minimum stock requirements.
- Identify medicines with insufficient inventory.
- Support better stock management decisions.

4.4 AI-Powered Inventory Optimization

- Integrates with the QpiAI API.
- Uses an external optimization service to support inventory-related decision-making.
- Connects the application's inventory data with the optimization functionality.

The exact optimization objective and algorithm depend on the implementation configured in the application.

4.5 Hospital Inventory Records

- Organize medicine information using hospital-specific records.
- Maintain batch-level inventory information.
- Support structured inventory data processing.

---

5. Application Workflow

The general application workflow is:

1. Inventory Data Input: Hospital medicine inventory data is provided to the application.
2. Data Processing: The application processes medicine names, batch IDs, quantities, expiry dates, and other inventory information.
3. Expiry Monitoring: Medicine records are evaluated using their expiry dates.
4. Stock Monitoring: Available stock is compared against minimum stock requirements.
5. Optimization: Relevant inventory information is used with the QpiAI API integration for the configured optimization task.
6. Results: The application presents inventory information and optimization results through its interface.

---

6. AI-Powered Optimization Using QpiAI

An important component of this project is its integration with the QpiAI API.

QpiAI provides the external API service used by the application for its optimization functionality.

Why QpiAI?

Traditional inventory monitoring can identify problems such as low stock and approaching expiry dates. Optimization can help take inventory decision-making further by evaluating the configured inventory problem.

Integration Workflow

1. The application prepares the relevant inventory information.
2. The application communicates with the QpiAI API using an API key.
3. The optimization request is submitted to the external service.
4. The application receives the API response.
5. The returned optimization output is processed by the application.

Note: The API key is a credential and must never be published in the GitHub repository.

---

7. Technology Stack

Technology| Purpose
Python| Core application development
QpiAI API| External optimization integration
CSV| Hospital inventory data storage and input
Git & GitHub| Version control and project hosting
Python Libraries| Data processing and application functionality

Additional frameworks and libraries are documented in "requirements.txt".

---

8. Project Structure

medicine-expiry-optimizer/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── screenshots/
│   ├── dashboard.png
│   ├── hospital-stock.png
│   └── expiry-tracking.png
│
├── app.py
│
├── bengaluru_hospital_stock_demo.csv
│
├── requirements.txt
│
├── README.md
│
└── .gitignore

File Descriptions

File/Folder| Description
".devcontainer/"| Development container configuration
"screenshots/"| Application screenshots
"app.py"| Main Python application
"bengaluru_hospital_stock_demo.csv"| Sample hospital inventory dataset
"requirements.txt"| Python dependencies
"README.md"| Project documentation
".gitignore"| Excludes unnecessary and sensitive files

---

9. Dataset Description

The project includes a sample dataset named:

"bengaluru_hospital_stock_demo.csv"

The dataset contains hospital medicine inventory information.

Dataset Columns

Column| Description
Hospital| Hospital name
Medicine| Medicine name
Batch ID| Unique medicine batch identifier
Stock| Available stock quantity
Minimum Stock| Minimum required stock
Expiry Date| Medicine expiry date
Storage| Storage requirements
Unit| Measurement unit
Unit Price (₹)| Medicine unit price
Location| Hospital or inventory location

The included CSV is a demonstration dataset and should not be treated as actual hospital inventory information.

---

10. Installation and Setup

Prerequisites

- Python 3.x
- Git
- Visual Studio Code (recommended)
- Internet connection for API communication

Step 1: Clone the Repository

git clone https://github.com/prajwal67676-netizen/medicine-expiry-optimizer.git

Step 2: Navigate to the Project

cd medicine-expiry-optimizer

Step 3: Create a Virtual Environment

python -m venv venv

Activate it on Windows:

venv\Scripts\activate

Step 4: Install Dependencies

pip install -r requirements.txt

---

11. QpiAI API Configuration

The application requires a valid QpiAI API key for its external optimization integration.

API Key Setup

1. Obtain your API key from the relevant QpiAI service.
2. Configure the key in the application using a secure environment variable or secret-management mechanism.
3. Ensure the application reads the configured key before making API requests.

Example environment variable:

QPIAI_API_KEY=your_api_key_here

For Windows PowerShell:

$env:QPIAI_API_KEY="your_api_key_here"

Security precautions:

- Never hardcode API keys in publicly accessible source code.
- Never upload ".env" files containing credentials.
- Keep API credentials out of Git commits.
- Rotate the key immediately if it is accidentally exposed.

The environment variable name must match the one used by the application code.

---

12. Running the Application

Run the application using the appropriate command for the framework configured in "app.py".

For a standard Python application:

python app.py

If the application is built using Streamlit, use:

streamlit run app.py

---

13. Expected Outcomes

The project aims to support:

- Better visibility into hospital medicine inventory.
- Improved identification of medicines approaching expiry.
- More effective monitoring of minimum stock requirements.
- Reduced risk of avoidable medicine wastage.
- AI-assisted inventory optimization.
- More organized inventory management.

---

14. Future Enhancements

Potential improvements include:

- Real-time integration with hospital inventory databases.
- Automated expiry notifications.
- Multi-hospital inventory synchronization.
- Advanced demand forecasting.
- Medicine consumption prediction.
- Automated stock redistribution recommendations.
- Interactive inventory analytics dashboards.
- Role-based access for hospital administrators.

---

15. Contributors

Project: Medicine Expiry Optimizer

Developer: Prajwal L

GitHub: "prajwal67676-netizen" (https://github.com/prajwal67676-netizen)

---

📄 License

This project is intended for educational and development purposes. Licensing terms can be added through the repository's LICENSE file.

---

⭐ If you find this project interesting, consider exploring the repository and its implementation.
