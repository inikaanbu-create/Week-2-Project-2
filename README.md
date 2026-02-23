# Week-2-Project-2
Statistical plots &amp; distribution analysis
*For project 2, following code..*

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np

# Sample dataset
data = {
    "region": np.random.choice(["A", "B"], 200),
    "sales": np.random.normal(500, 100, 200)
}

df = pd.DataFrame(data)

# -------------------------
# Histogram
# -------------------------
plt.figure(figsize=(8,5))
sns.histplot(df['sales'], kde=True)
plt.title("Sales Distribution")
plt.savefig("histogram_kde.png")
plt.close()

# -------------------------
# Boxplot by Region
# -------------------------
plt.figure(figsize=(6,4))
sns.boxplot(x='region', y='sales', data=df)
plt.title("Sales by Region")
plt.savefig("boxplot_region.png")
plt.close()

# -------------------------
# Outlier Detection
# -------------------------
Q1 = df['sales'].quantile(0.25)
Q3 = df['sales'].quantile(0.75)
IQR = Q3 - Q1

outliers = df[(df['sales'] < (Q1 - 1.5 * IQR)) |
              (df['sales'] > (Q3 + 1.5 * IQR))]

# -------------------------
# Export Interpretation
# -------------------------
with open("project2_summary.txt", "w") as f:
    f.write("Sales distribution is approximately normal.\n")
    f.write(f"Detected {len(outliers)} potential outliers.\n")
