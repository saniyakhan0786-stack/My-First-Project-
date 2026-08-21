# My-First-Project-
I selected a suitable sales dataset and explored its structure by examining the columns, data types, and overall data quality. This helped me understand the dataset before starting the cleaning and analysis process.
# Basic information about the dataset

print("Number of rows:", df.shape[0])
print("Number of columns:", df.shape[1])

print("\nColumn names:")
print(df.columns.tolist())

print("\nData types:")
print(df.dtypes)

print("\nMissing values:")
print(df.isnull().sum())

print("\nDuplicate rows:")
print(df.duplicated().sum())

print("\nBasic statistics:")
print(df.describe())
