# Coupon Redemption Curves

Notebooks that model how coupon redemptions fall over time after an offer is issued, using exponential decay curves fitted with SciPy.

## Method

Each curve has the form `y = a * exp(-b * x)`:

- `x` is the number of days since the offer was issued
- `y` is the redemption share, from the `Total_Dist_Percent` column
- `a` and `b` are estimated with `scipy.optimize.curve_fit`, which uses the Levenberg-Marquardt algorithm

A larger `b` means redemptions fall faster.

Coupons are fitted separately by how they were distributed: Sunday newspaper inserts (FSI), paperless, print at home, handouts and on-pack, and all other media.

## Files

| File | Contents |
| --- | --- |
| `Redemption_Curves.ipynb` | Main version, with method notes and a curve for all coupons combined |
| `Redemption_Curves_2.ipynb` | Google Colab version, fitted to a different data file |

Both notebooks include saved charts and fitted formulas.

## Running it

The input data is not included. The notebooks read a CSV with `Media_Type`, `Time_Since_Issue` and `Total_Dist_Percent` columns, so change the path in `pd.read_csv()` to your own file.

## Known issue

The printed R-squared values are not reliable, because `r_squared()` calculates the total sum of squares incorrectly. This does not affect the fitted curves.

**Stack:** Python, SciPy, NumPy, pandas, Matplotlib
