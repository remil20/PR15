# DAT Practical 15

## Title
Structured Summarization and Visual Interpretation of Tabular Data Using Python

## Objective
To read tabular data from a CSV file, summarize the dataset using Python, perform categorical interpretation, and visualize the distribution of heights using a box plot.

## Files Included
- `PR15.ipynb` - original notebook
- `README_PR15.md` - project overview for GitHub
- `practical15_output.png` - output visualization summary
- `practical15_artifacts.xlsx` - Excel workbook with data, summary, and dashboard sheets
- `practical15_powerbi_dashboard.png` - Power BI style dashboard mockup
- `practical15_powerbi_guide.md` - steps to rebuild the dashboard in Power BI
- `practical15_reconstructed_data.csv` - reconstructed CSV used for deliverables

## Dataset Used
The notebook refers to `/content/PR15 Dataset.csv`, but the CSV file was not uploaded with the notebook.  
So the dataset in this repository was **reconstructed from the notebook's printed output**.

## Reconstructed Columns
- Region
- Height
- Rainfall
- Hill_Name
- Difficulty

## Python Tasks Performed
1. Loaded tabular data using pandas
2. Displayed dataset snapshot
3. Calculated summary statistics
4. Listed dataset columns
5. Computed region-wise average height
6. Computed difficulty-wise average height
7. Generated a box plot for height distribution

## Key Results
- Total records: 12
- Average height: 1104.58 meters
- Average rainfall: 181.08
- Highest hill height: 1505 meters
- Lowest hill height: 760 meters

## Region-wise Average Height
Region
North      1318.33
South       916.67
East       1172.50
West        905.00
Central    1197.50

## Difficulty-wise Average Height
Difficulty
Low        840.0
Medium    1045.0
High      1377.5

## Conclusion
This practical demonstrates how Python can be used for structured summarization and visual interpretation of tabular data. Using pandas and matplotlib, the dataset was analyzed efficiently and the distribution of heights was understood using summary statistics and plots.

## Note
Because the source CSV was not provided, the reconstructed dataset is based on the visible notebook output and is intended for GitHub documentation, Excel reporting, and dashboard creation.
