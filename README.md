# Battery Data Analysis (Updated)

This project analyzes lithium-ion battery data to understand its performance, usage patterns, data quality, and future behavior using machine learning.

## Objective

The goal of this project is to:

- Clean and validate battery data
- Analyze charging and discharging behavior
- Measure battery efficiency and energy flow
- Detect anomalies and abnormal days
- Predict battery discharge duration using ML

## Project Structure

```
Battery Analysis/
│
├── data/
│   ├── battery_data_logs.csv
│   ├── data_code_details.csv
│
├── output/
│   ├── cleaned_dataset.csv
│   ├── analysis_dataset.csv
│   ├── daily_count.csv
│   ├── daily_energy.csv
│
├── notebook/
│   ├── battery_analysis.ipynb
│
├── README.md
├── .gitignore
```

## Key Improvements (Updated Version)

- Improved cycle detection using state transitions and unique cycle IDs
- Corrected duration calculation using actual time differences instead of fixed intervals
- Fixed energy calculation using cumulative difference (Ah_in_diff, Ah_out_diff)
- Handled missing and irregular timestamp intervals (time_diff filtering)
- Enhanced data availability analysis for better data quality assessment
- Added anomaly detection for abnormal cycle durations
- Improved daily efficiency analysis and usage classification
- Integrated machine learning with realistic battery degradation modeling
- Extended prediction from single value to multiple future scenarios

## Key Analysis Performed

- Data availability analysis (96 records/day expectation)
- Battery state classification (charging, discharging, idle)
- Cycle detection and usage pattern analysis
- Cycle duration calculation and anomaly detection
- Energy flow and efficiency calculation
- Idle time analysis
- Day-wise efficiency tracking
- Peak charging day detection
- Usage classification (Low Data, Normal, Good Usage)
- Abnormal day detection

## Machine Learning Integration

- Model: Linear Regression
- Feature: total_cycles (log-transformed)
- Target: avg_discharge_time

### Key Concepts:

- Log transformation applied to handle non-linear behavior
- Realistic decay logic added to avoid incorrect increasing predictions
- Multi-scenario prediction used to analyze future battery degradation

## Key Findings

- Battery usage is not consistent across days
- Some days have missing or extra data affecting quality
- Charging generally takes longer than discharging
- Battery efficiency varies over time
- Significant idle time indicates under-utilization
- Some abnormal days show poor performance
- Battery backup decreases gradually with increasing usage cycles

## Summary of Insights

- Data quality directly impacts analysis accuracy
- Battery performance varies day by day
- Usage classification helps identify performance patterns
- Degradation follows a logarithmic trend, not linear
- ML model provides realistic future battery behavior estimation

## Deliverables

- Cleaned dataset (CSV)
- Processed datasets for analysis
- Final combined dataset (Excel)
- Jupyter Notebook with full workflow
- Visualizations and graphs
- Machine learning prediction results

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## How to Run

1. Install dependencies:
   pip install -r requirements.txt
2. Open the notebook from the `notebook/` folder
3. Run all cells step by step
4. Ensure data files are placed inside the `data/` folder
