**Link**---https://colab.research.google.com/drive/1fs33jdL7Ln7yV_ElE94CV398CVA2jLJC<br>
# Python-DA-Assignment-2---Data-Visualization
Handling Missing Values (Data Cleaning)

Missingness Detection: Auditing columns to identify null/NaN counts and proportions.

Imputation Strategies:

Numerical columns: Filling missing values using mean (when roughly symmetric) or median (preferred when skewed or containing outliers, such as fares/tips/distances).

Categorical columns: Filling missing values using mode (most frequent category).

Row Removal (Dropna): Dropping rows where critical fields cannot be reasonably imputed so downstream aggregations and plots remain trustworthy.
Matplotlib / Pandas PlotsLine Chart (pickup timestamp vs. fare):<br><br>
Connects data points in chronological order to show trends, spikes, or surges over time. Because raw trip-level timestamps are dense, resampling (e.g., hourly or daily averages) usually makes patterns much easier to spot.<br><br>
Bar Chart (total fare by pickup_borough): Uses rectangular bars whose heights represent aggregated totals for discrete categories, making it easy to compare which boroughs generate the most cumulative fare revenue.<br><br>
Pie Chart (trip counts by payment method): Divides a circle into slices proportional to each category's share of the total. It works best for a small number of categories (like credit card vs. cash) so slice angles remain readable.<br><br>
Histogram (distance distribution): Groups continuous numeric values into adjacent intervals ("bins") and plots the count per bin. Adjusting the number of bins controls the trade-off between fine detail and visual noise, and highlights right skew (many short trips, fewer long ones).<br><br>
Box Plot (tip by pickup_borough): Summarizes each category's distribution using five key markers—minimum (within fences), Q1 (25th percentile), median (Q2), Q3 (75th percentile), and maximum—plus individual outliers beyond the whiskers.<br><br>Seaborn Plots<br><br>
Count Plot (pickup_borough trip counts): A specialized bar chart that automatically counts rows per category without manual grouping, showing trip volume rather than dollar totals<br><br>.Scatter Plot (distance vs. fare, colored by pickup_borough): Plots individual observations as (x, y) points to reveal correlation, linearity, clusters, and anomalies; color (hue) lets you see whether boroughs follow different pricing or distance patterns.<br><br>Heatmap (correlation matrix of distance, fare, tip, tolls, total): Displays a grid of correlation coefficients (typically $-1$ to $+1$) shaded by a color scale so you can quickly spot strongly co-moving variables.<br><br>Pair Plot (distance, fare, tip, total, colored by pickup_zone): Creates a matrix of scatter plots for every variable pair with distributions along the diagonal, helping you compare multi-variable relationships across zones (though high zone cardinality can make legends crowded).<br><br>Violin Plot (fare by payment method): Combines a mirrored kernel density estimate (shape/width) with summary statistics (often a mini box/quartile indicator inside), revealing skewness, spread, and multiple peaks that a box plot alone can hide.
