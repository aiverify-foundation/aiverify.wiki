Quick Start Guide for V1: https://aiverify-foundation.github.io/aiverify/getting-started/quick-start-guide/

# Requirements
## System
- **OS** Linux or MacOS
- **CPU** > 4 cores
- **Memory** > 16GB
- **Free Space** > 10GB

Software
- **Docker**

# Overview
AI Verify Toolkit v2 introduces two modes for generating test reports, offering flexibility based on user preferences and workflows. The installation process has also been simplified using Docker Compose and Kubernetes. This guide provide example of how to run the toolkit using Docker Compose.

## Modes for Generating Reports
### Mode 1: Manual Test Execution and Upload
- **Description**: Run tests separately using the command line and upload the test results to the AI Verify Portal.
- **Use Case**: Ideal for users who prefer to execute tests independently and upload results for analysis.
### Mode 2: Automated Test Execution via Portal
- **Description**: Use the AI Verify Portal to run tests directly using the AI Verify Test Engine Worker.
- **Use Case**: Suitable for users who want a seamless, end-to-end testing experience within the portal.

# Installation Instructions
## Step 1: Download the Docker Compose File
Download the `compose.yaml` file from the official repository:
```sh
wget https://raw.githubusercontent.com/aiverify-foundation/aiverify/refs/heads/v2.x/deployment/docker-compose/compose.yaml  
```
**Note**: _Upon release, the link should change to `main` branch instead of `v2.x` branch._

## Step 2: Install and Start Services
### Mode 1 (Manual Test Execution and Upload)
Run the following command to install the portal and related services:
```sh
docker-compose --profile portal up -d  
```

### Mode 2 (Automated Test Execution via Portal)
Run the following command to install the portal, test engine worker, and related services:
```sh
docker-compose --profile portal --profile automated-tests-venv up -d  
```

After installation, you can access the portal at http://localhost:3000.

# Supported Models and Dataset formats
Refer to V1 Quick Start guide (**Preparing Input Files**) for reference on preparing input files. This section remains the same with addition of pytorch support. 

# Running Tests via Command Line  

## **Step 1: Install the Algorithm**  
All stock algorithms are available on PyPI. For example, to install the **Accumulated Local Effect** algorithm, run:  
```bash  
pip install aiverify-accumulated-local-effect  
```  

## **Step 2: Run the Test**  
Use the algorithm's command line tool to execute the test. Below is an example script:  

```bash  
#!/bin/bash  
root_path="<PATH_TO_FOLDER>/aiverify/stock-plugins/user_defined_files"  
python -m aiverify_accumulated_local_effect \  
    --data_path  $root_path/data/sample_bc_credit_data.sav \  
    --model_path $root_path/model/sample_bc_credit_sklearn_linear.LogisticRegression.sav \  
    --ground_truth_path $root_path/data/sample_bc_credit_data.sav \  
    --ground_truth default \  
    --model_type CLASSIFICATION  
```  

Replace `<PATH_TO_FOLDER>` with the actual path to your files.  

## **Step 3: Check the Output**  
If the test completes successfully, an output folder will be created containing:  
- `results.json`: Test results.  
- Other artifacts (e.g., images).  

## **Step 4: Upload Results**  
Zip the entire output folder and upload the zip file to the AI Verify Portal for further analysis and report.

For detailed instructions, refer to the `README.md` file under each algorithm folder in the [GitHub repository](https://github.com/aiverify-foundation/aiverify).  

# Running Tests via AI Verify Portal  

## **Prerequisites**  
Ensure the following services are running:  
- **Test Engine Worker**: At least one worker must be active.  
- **Valkey Service**: Required for task queue.  

## **Step 1: Upload the Model**  
1. Navigate to **Homepage → Manage → Models → Upload Model**.  
2. Follow the on-screen instructions to upload the model file to be tested.  

## **Step 2: Upload the Dataset**  
1. Navigate to **Homepage → Manage → Data → Upload Dataset**.  
2. Follow the on-screen instructions to upload the test and ground truth datasets.  

## **Step 3: Run the Test**  
1. Go to **Homepage → Manage → Test Results → Run New Tests**.  
2. Configure the test parameters and initiate the test.  

## **Step 4: View Results**  
If the test completes successfully, the results will be automatically uploaded to the portal. You can view and analyze the results directly within the portal.  

# Completing the AI Verify Process Checklist  

## **Step 1: Access the Checklist Section**  
1. Navigate to **Homepage → Manage → User Inputs → AI Verify Process Checklists**.  

## **Step 2: Create or Update a Checklist**  
- **Create a New Checklist**: Click **“Add Checklists”** to create a new checklist.  
- **Update an Existing Checklist**: Click on an existing checklist to update it.  

## **Step 3: Fill in the Checklist**  
1. Click on each checklist item to provide the required information.  
2. Use the **sidebar on the left** to track your progress.  

## **Step 4: Export or Import Checklists (Optional)**  
- **Export to Excel**: Export the AI Verify checklists to an Excel file for offline editing.  
- **Import from Excel**: Import an updated checklist from an Excel file.  

# Selecting the Fairness Tree Using Fairness Metrics  
This process allows you to configure and apply fairness metrics to your fairness classification tests within the AI Verify Portal.

## **Step 1: Access the Fairness Tree Section**  
1. Navigate to **Homepage → Manage → User Inputs → Fairness Tree**.  

## **Step 2: Select Fairness Metrics**  
1. Follow the on-screen instructions to select the appropriate fairness metrics.  
2. Ensure the test is a **fairness classification test**, as this feature is only applicable for such tests.  

# Generating the AI Verify Report  

## **Step 1: Create a New Project**  
1. Navigate to **Homepage → Create New Project**.  
2. Enter the **Project Name**, **Description**, **Title**, and **Name**.  
3. Select the template: **“AI Verify Summary Report Template for Classification Models”**.  

## **Step 2: Configure User Inputs**  
1. On the **User Inputs** page, select the following:  
   - **AI Model** to test.  
   - **Test Results** uploaded to the portal.  
   - **AI Verify Process Checklists**.  
   - **Fairness Tree** records (if applicable).  
2. Click the **Next** button to proceed.  

## **Step 3: View and Download the Report**  
1. The web report will be generated and displayed.  
2. Use the **Print** button to download the report in your preferred format.  
