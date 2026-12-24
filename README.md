# HVAC Fault Classification Using Sensor Data

## Project Overview

Can machine learning help distinguish a fan fault from a sensor fault using HVAC sensor readings?

I explored this question during my data analyst internship, drawing on HVAC fault patterns and case studies I researched. I used a public dataset to compare models and understand the kinds of mistakes they made.

This is an exploratory project, not a deployed fault-detection system.

## Dataset

I used the `combined_FDD` workbook from the [Figshare HVAC dataset](https://figshare.com/articles/dataset/A_semi-labelled_dataset_for_fault_detection_in_air_handling_units_from_a_large-scale_office/25909813/1?file=46583692).

The workbook contains **5,471 records**:

- 4,246 labeled **fan fault**
- 1,225 labeled **sensor fault**

The workbook contains January 2024 timestamps. Its dates and labels differ from the Figshare description and a related paper. I have not established why.

## My Approach

1. Checked the labels, timestamps, missing values, and sensor columns.
2. Used earlier timestamps for training and held out later timestamps for testing.
3. Compared a majority-label baseline, Random Forest, XGBoost, and XGBoost with SMOTE.
4. Looked at precision, recall, and confusion matrices alongside overall accuracy.

SMOTE was applied only to the training data.

## Results

In one saved exploratory test run containing 1,394 records:

| Model | Sensor-fault records correctly classified | Fan-fault records mislabeled as sensor faults |
|---|---:|---:|
| XGBoost | 160 of 227 | 103 of 1,167 |
| XGBoost + SMOTE | 210 of 227 | 221 of 1,167 |

SMOTE helped the model identify more sensor-fault records in this test, but it also caused more fan-fault records to be labeled as sensor faults. I wanted to look at both types of mistakes instead of relying on accuracy alone.

These counts represent records, not necessarily separate maintenance incidents. Results may differ across package versions.

## Visualizations

### Fault Labels in the Workbook

![Bar chart showing 4,246 fan-fault records and 1,225 sensor-fault records](fault-label-counts.png)

The workbook contains more fan-fault records than sensor-fault records. These are records, not necessarily separate fault incidents.

### Model Comparison

![Comparison of XGBoost and XGBoost with SMOTE](model-comparison.png)

In this exploratory test, the model with SMOTE correctly classified more sensor-fault records but also mislabeled more fan-fault records as sensor faults.

### Confusion Matrices

![Confusion matrices for XGBoost and XGBoost with SMOTE](confusion-matrices.png)

The rows show the workbook labels, and the columns show the models’ predictions.

## Limitations

- The workbook contains no normal-operation examples. The models distinguish two fault labels; they cannot determine whether equipment is normal or faulty.
- Equipment and fault-episode IDs were not established, so training and test records may not be fully independent.
- I compared several models on the same holdout, making this an exploratory evaluation rather than an untouched final test.
- The project does not demonstrate deployment, energy savings, or faster maintenance.

## Tools

Python, pandas, scikit-learn, XGBoost, imbalanced-learn, and Jupyter Notebook.

## View and Run the Notebook

Open [AHU_Fault_Classification.ipynb](AHU_Fault_Classification.ipynb) to see the analysis.

To run it locally:

1. Download the workbook from Figshare.
2. Put the workbook and the `charts` folder in the same folder as the notebook.
3. Install the packages listed in the notebook.
4. Restart the Jupyter kernel and run all cells.

The interactive charts are saved snapshots and may not display in GitHub’s notebook viewer. The notebook checks whether they match the current run.

## Learning and AI Assistance

I used AI tools to help me learn about SMOTE and HVAC fault detection and diagnosis (FDD) concepts, develop and troubleshoot parts of the notebook code, create the chart code, and revise the documentation.

After discussing the options, I chose to include these charts because they help explain the project: the label-count chart shows the class imbalance, the confusion matrices show where the models made mistakes, and the model comparison shows the trade-off associated with SMOTE.

I also learned through independent study, coursework, and HVAC case studies from my internship. This project explores whether sensor readings can help distinguish two fault labels; it does not implement a complete FDD system.

## Next Steps
- Contact the dataset author to clarify the differences in dates and labels and ask whether equipment or fault-episode IDs are available.
- Explore testing a selected model on new time periods or equipment, if suitable data becomes available.
- Investigate normal-operation data if the goal is to detect faults rather than distinguish fault types.
- Discuss the results and possible uses with an HVAC expert before considering real-world use.
- Clarify the dataset’s dates, labels, and available equipment identifiers.
- Evaluate a selected approach on genuinely new data.
- Include normal-operation examples if the goal is to detect faults rather than distinguish fault types.
- Consult an HVAC expert before considering operational use.
