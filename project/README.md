# Employee Data Analysis

This project cleans employee data and performs exploratory analysis and reporting.

## Requirements

- Python 3.10+
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- nbconvert

Install dependencies:

```powershell
cd C:\Users\DELL\Task\project
py -m pip install -r requirements.txt
```

## Run the project

1. Open a terminal in the `project` directory.
2. Launch Jupyter:

   ```powershell
   py -m jupyter notebook notebooks
   ```

3. Run notebooks in order:
   - `Day5_task1.ipynb` - cleaning
   - `Day5_task2.ipynb` - exploratory analysis
   - `Day5_task3.ipynb` - visualisations
   - `Day5_Task4.ipynb` - report

The notebooks read `clean_data.csv` or source CSV files from `data/`. Task 3 writes PNG figures to `reports/figures/`.

## Export the report

From the `project` directory:

```powershell
py -m jupyter nbconvert --to html --output report.html notebooks\Day5_Task4.ipynb
```

The report is written to `project/report.html`.
