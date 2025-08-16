### Data Cleaning and Preprocessing
```python
import pandas as pd

# Load the dataset
df = pd.read_csv("datasets/economic.csv")

# List the columns that need to be cleaned
cols_to_clean = [
    "People using at least basic drinking water services (% of population)",
    "People using at least basic sanitation services (% of population)"
]

# Iterate through the columns to remove periods and convert to numeric
for col in cols_to_clean:
    # Convert to string,remove the "." separator, then convert to numeric
    df[col] = df[col].astype(str).str.replace(".",",",regex=False)

# Convert the column names to all lowercase and replace spaces with underscores
df.columns = df.columns.str.lower().str.replace(" ","_",regex=False)

# Save the cleaned data to a new CSV file
df.to_csv("datasets/economic_cleaned.csv",index=False)
print("Saved Successfully")

# Display the data types after cleaning to confirm the changes
print(df.info())
```