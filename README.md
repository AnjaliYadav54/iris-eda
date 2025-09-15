# Iris Dataset EDA

## Dataset
- Classic Iris flower dataset.
- 150 samples, 5 columns (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`).
- 3 species: Setosa, Versicolor, Virginica.

## Visualizations
### Pairplot
![Pairplot](screenshots/pairplot.png)

### Boxplot (Sepal Length)
![Boxplot](screenshots/box_sepal_length.png)

### Violin Plot (Petal Length)
![Violin](screenshots/violin_petal_length.png)

### Strip Plot (Sepal Length points)
![Strip](screenshots/strip_sepal_length.png)

### Density Plot (Petal Width)
![Histogram KDE](screenshots/hist_kde_petal_width.png)

### Correlation Heatmap
![Heatmap](screenshots/heatmap_corr.png)

## Insights
1. Petal length and width are most discriminative; Setosa is clearly separated.  
2. Versicolor and Virginica overlap on some sepal measurements but differ in petal measurements.  
3. Petal length & width have strong positive correlation.  
4. Setosa distributions have lower variance; Virginica tends to have higher values and variance.
