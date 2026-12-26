
# DataMind – AI Data Analyst

### Turn raw data into meaningful insights.

DataMind is a data analytics dashboard designed to help users explore datasets, understand important business metrics, and generate useful insights through a simple and interactive interface.

It allows users to upload CSV files, analyze numerical data, visualize trends, and ask basic questions about their datasets.

---

## Why We Created DataMind

Businesses and individuals often work with large amounts of raw data. Understanding this data manually can be time-consuming and difficult, especially for users without technical or analytical knowledge.

We created DataMind to make data analysis simpler, faster, and more accessible.

Our goal is to provide a user-friendly platform where users can upload their datasets, view important statistics, understand trends through visualizations, and get quick answers to basic data-related questions.

---

## Project Objectives

- Simplify the process of analyzing datasets.
- Convert raw CSV data into meaningful information.
- Display important metrics through an interactive dashboard.
- Visualize data using charts and graphs.
- Help users identify high and low values.
- Provide a simple question-based data analysis experience.
- Make data exploration accessible to non-technical users.

---

## Key Features

### 1. CSV File Upload
Upload CSV files directly from your computer and load the dataset into the dashboard.

### 2. Interactive Dashboard
View important performance metrics such as total revenue, average revenue, and number of records.

### 3. Data Visualization
Understand numerical information through interactive charts and graphical representations.

### 4. Data Analysis
Calculate totals, averages, highest values, and lowest values from uploaded datasets.

### 5. Ask DataMind
Enter basic questions about your dataset and receive calculated answers.

### 6. Dataset Preview
View uploaded dataset records and explore the available columns.

### 7. Search Functionality
Search through the dataset to find relevant information.

### 8. Export Report
Export analyzed data for further use.

### 9. Responsive Interface
A clean dashboard interface designed to work across different screen sizes.

---

## How DataMind Works

DataMind follows a simple data analysis workflow:

1. **Upload Dataset:** The user selects and uploads a CSV file.
2. **Read Data:** The application reads the uploaded file using browser-based file handling.
3. **Process Data:** The CSV content is converted into rows and columns.
4. **Calculate Metrics:** The application calculates totals, averages, and other basic statistics.
5. **Visualize Results:** The processed information is displayed through dashboard cards and charts.
6. **Ask Questions:** Users can enter supported questions to retrieve basic calculated results.
7. **Export Results:** Users can export the available data for further analysis.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| TypeScript | Application logic and type safety |
| Vite | Development server and build tool |
| HTML | Web page structure |
| CSS | Styling and responsive design |
| Recharts | Data visualization |
| Lucide React | Icons |
| JavaScript FileReader API | Reading uploaded CSV files |

---

## How to Run the Project Locally

### Prerequisites

- Node.js
- npm
- Visual Studio Code

### Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Move into the project folder:

```bash
cd DataMind
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### Create Production Build

```bash
npm run build
```

---

## Example Dataset

DataMind can analyze CSV datasets containing numerical columns.

Example:

```csv
month,revenue,orders,region
January,10000,100,North
February,20000,150,South
March,30000,200,East
April,40000,250,West
```

Example analysis:

- Total Revenue: 100000
- Total Orders: 700
- Average Revenue: 25000
- Highest Revenue: April – 40000
- Lowest Revenue: January – 10000

---

## Current Implementation

The current version uses client-side CSV processing and deterministic calculations for supported questions.

It does not currently use a connected large language model (LLM) or external AI API. The Ask DataMind feature handles basic supported analytical questions using application logic.

---

## Future Enhancements

- Integration with an LLM-powered AI assistant.
- Advanced natural language data querying.
- Support for Excel and additional file formats.
- Advanced statistical analysis.
- Data cleaning and missing-value detection.
- Automated business reports.
- User authentication and saved analysis history.
- Backend integration and database support.

---

## Project Purpose

DataMind was developed as a practical learning project to explore frontend development, data processing, data visualization, and interactive analytics.

It demonstrates how web technologies can be combined to make data exploration easier and more understandable.

---

**DataMind – Making Data Easier to Understand.**
