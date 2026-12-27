# Austin Housing Price Analysis

This project predicts home prices in Austin, Texas, using property details, location and school ratings.

The dataset has 15,171 listings. After keeping only single-family homes, the model uses **14,241**.

## Results

| Model | R² | Average error (MAE) |
| --- | ---: | ---: |
| Baseline Random Forest | 0.61 | $130,538 |
| Improved Random Forest | **0.71** | **$99,844** |

The improved model adds location, bedrooms and bathrooms, uses more trees, and predicts the log of the price to reduce the effect of very expensive homes.

## Key insights

- **Size matters most:** living area is the strongest predictor of price.
- **Location comes next:** latitude and longitude rank second and third.
- **Other useful features:** number of bathrooms, school rating and house age.

## Tools

- **Analysis:** Python, Pandas, NumPy
- **Modeling:** Scikit-learn (Random Forest)
- **Visualization:** Matplotlib, Seaborn, Folium (interactive heatmap)

## How to run it

1. Open `Austin_Housing_Analysis.ipynb` in Google Colab.
2. Upload `austinHousingData.csv` to the Colab files panel.
3. Run the cells in order.
