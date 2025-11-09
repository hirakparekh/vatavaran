# Processed Data Directory

## Dataset Location

The main dataset `combined_plus_sensor_data.csv` (338.94 MB) has been moved to:

**Location:** `C:\Users\operator\Desktop\vatavaran_datasets_backup\`

This was done to keep the GitHub repository under the 100 MB file size limit.

## Dataset Information

- **File**: combined_plus_sensor_data.csv
- **Size**: 338.94 MB
- **Records**: 1,495,441 measurements
- **Date Range**: June 16, 2021 to July 6, 2022 (384 days)
- **Columns**: date_time, temperature, humidity, pressure, light, rpi_id

## How to Use the Dataset

### Option 1: Copy from Backup
```bash
# Copy the dataset back to this folder when needed
copy C:\Users\operator\Desktop\vatavaran_datasets_backup\combined_plus_sensor_data.csv data\processed\
```

### Option 2: Update Path in Scripts
Update the file path in your scripts to point to the backup location:
```python
data_file = r"C:\Users\operator\Desktop\vatavaran_datasets_backup\combined_plus_sensor_data.csv"
```

### Option 3: Download from Cloud
If you upload the dataset to cloud storage (Google Drive, Dropbox, etc.), add the download link here.

## For Contributors

If you're cloning this repository and need the dataset:
1. Contact the repository owner for access to the dataset
2. Place the file in this directory: `data/processed/`
3. The scripts will work automatically

## Alternative: Use Sample Data

For testing purposes, you can create a sample dataset:
```python
import pandas as pd

# Load full dataset from backup
df = pd.read_csv(r"C:\Users\operator\Desktop\vatavaran_datasets_backup\combined_plus_sensor_data.csv")

# Create sample (first 10,000 rows)
df_sample = df.head(10000)
df_sample.to_csv('data/processed/sample_data.csv', index=False)
```

---

**Note**: The dataset is essential for training the LSTM model. The pre-trained model in `trained_models/` can be used without the dataset.
