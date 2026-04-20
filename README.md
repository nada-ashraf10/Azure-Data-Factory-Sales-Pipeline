# Sales Data Processing Pipeline using Azure Data Factory

## 📌 Project Overview
This project demonstrates a complete **ETL (Extract, Transform, Load)** workflow developed within **Azure Data Factory (ADF)**. The goal was to take raw sales data, perform a business logic calculation to determine total revenue per order, and store the cleaned results in Azure Blob Storage.

## 🛠️ Tech Stack
* **Orchestration:** Azure Data Factory
* **Compute:** Azure Data Flow (Apache Spark-based)
* **Storage:** Azure Blob Storage
* **Format:** Delimited Text (CSV)

## 🏗️ Pipeline Architecture
The pipeline follows a streamlined three-step process:

1.  **Source (`sales.csv`):** Ingesting raw sales records from Azure Blob Storage.
2.  **Transformation (`Derived Column`):** * Applied a transformation to calculate the `Total Amount`.
    * **Logic:** `quantity * unit_price`
3.  **Sink (Output):** Writing the enriched data back to the storage container.

---

## 📊 Visual Documentation

### 1. Data Flow Design
This shows the visual transformation logic where the data is ingested, processed, and directed to the destination.
![Data Flow Design](dataflow.png)

### 2. Data Enrichment (Calculated Columns)
A preview of the data showing the successfully calculated `Total Amount` column before finalizing the load.
![Data Preview](dataflow_preview.png)

### 3. Pipeline Execution Monitoring
Proof of successful execution. The pipeline was validated and triggered, completing with a `Succeeded` status.
![Pipeline Execution](pipline.png)

### 4. Final Destination (Azure Blob Storage)
The processed files as they appear in the Azure Storage Container, ready for business use.
![Final Output](cleaned_csv.png)

---

## 🚀 How to Replicate
1.  Upload the `sales.csv` to your Azure Blob Storage.
2.  Import the provided `pipeline1.json` and `dataflow1.json` into your Azure Data Factory instance.
3.  Update the Linked Services to point to your specific Storage Account.
4.  Trigger the pipeline.
