# Code Folder

This folder contains code files for your project.

import pandas as pd
import marimo as mo
import statsmodels.api as sm
from scipy import stats
import numpy as np
from statsmodels.stats.diagnostic import (
    het_breuschpagan,
    acorr_breusch_godfrey
)
from statsmodels.stats.stattools import durbin_watson
from statsmodels.stats.outliers_influence import variance_inflation_factor

df = pd.read_csv(
    r"C:\da-401\Net_generation_for_all_sectors.csv",
    skiprows=4
)

employment_df = pd.read_csv(
    r"C:\da-401\Fossil employment and generation.csv"
)

mo.vstack([employment_df, df])



FIGURE 1: 
import seaborn as sns
import matplotlib.pyplot as plt

f13_fig1, f13_ax1 = plt.subplots(figsize=(10, 6))

for f13_source in f13_share_df.columns:
    f13_ax1.plot(
        f13_years,
        f13_share_df[f13_source],
        marker="o",
        label=f13_source
    )

f13_ax1.set_title(
    "U.S. Electricity Generation Share by Source, 2015–2025, Figure 1"
)
f13_ax1.set_xlabel("Year")
f13_ax1.set_ylabel("Share of Total U.S. Electricity Generation (%)")
f13_ax1.set_xticks(f13_years)
f13_ax1.legend()
f13_ax1.grid(True, alpha=0.3)
f13_fig1.tight_layout()
plt.show()


FIGURE 2:

fig, ax = plt.subplots(figsize=(9, 5))

ax.plot(
    employment_df["Year"],
    employment_df["Fossil_Employment"],
    marker="o",
    label="Fossil Fuel"
)

ax.plot(
    employment_df["Year"],
    employment_df["NonFossil_Employment"],
    marker="o",
    label="Non-Fossil Fuel"
)

ax.set_title("U.S. Electricity Generation Employment, 2015–2025, Figure 2")
ax.set_xlabel("Year")
ax.set_ylabel("Employment")
ax.legend()
ax.grid(True, alpha=0.3)

fig.tight_layout()
plt.show()


FIGURE 3:

f13_fig3b, f13_ax3b = plt.subplots(figsize=(10, 6.5))

f13_ax3b.scatter(f13_df["Fossil_Gen_Change"], f13_df["Fossil_Emp_Change"],
                 label="Fossil", marker="o", color="#A64B2A")
f13_ax3b.scatter(f13_df["NonFossil_Gen_Change"], f13_df["NonFossil_Emp_Change"],
                 label="Non-fossil", marker="^", color="#2E6F40")

f13_trends = [
    (f13_pooled_gen, f13_pooled_emp, "--", "gray", f"Pooled trend (r = {f13_r_pooled:.2f})"),
    (f13_df["Fossil_Gen_Change"], f13_df["Fossil_Emp_Change"], ":", "#A64B2A", f"Fossil trend (r = {f13_r_fossil:.2f})"),
    (f13_df["NonFossil_Gen_Change"], f13_df["NonFossil_Emp_Change"], ":", "#2E6F40", f"Non-fossil trend (r = {f13_r_nonfossil:.2f})"),
]
for f13_x, f13_y, f13_style, f13_color, f13_label in f13_trends:
    f13_slope, f13_intercept = np.polyfit(f13_x, f13_y, 1)
    f13_ax3b.plot(f13_xline, f13_intercept + f13_slope * f13_xline,
                  f13_style, color=f13_color, linewidth=2.5, label=f13_label)

f13_ax3b.axhline(0, linestyle="--", linewidth=0.8)
f13_ax3b.axvline(0, linestyle="--", linewidth=0.8)
f13_ax3b.set_title("Year-over-Year Generation Change vs. Employment Change, 2016\u20132025, Figure 3")
f13_ax3b.set_xlabel("Change in Generation Share (percentage points)")
f13_ax3b.set_ylabel("Employment % Change (year-over-year)")
f13_ax3b.legend(fontsize=11)
f13_ax3b.grid(True, alpha=0.3)
f13_fig3b.tight_layout()
plt.show()


FIGURE 4 and INTERACTION MODEL:


f13_long["dGen_x_NonFossil"] = f13_long["dGen"] * f13_long["NonFossil"]
f13_X_int = sm.add_constant(f13_long[["dGen", "NonFossil", "dGen_x_NonFossil"]])
f13_int_model = sm.OLS(f13_long["dEmp"], f13_X_int).fit()
print(f13_int_model.summary())

f13_bi = f13_int_model.params
f13_panels = {
    "(a) Interaction model: different intercept and slope": (
        f13_bi["const"], f13_bi["dGen"],
        f13_bi["const"] + f13_bi["NonFossil"], f13_bi["dGen"] + f13_bi["dGen_x_NonFossil"]),
    "(b) Category-adjusted model: different intercept, same slope": (
        f13_b0, f13_b1,
        f13_b0 + f13_b2, f13_b1),
}

f13_fig4, f13_axes4 = plt.subplots(1, 2, figsize=(13, 5.5), sharey=True)
for f13_ax, (f13_title, (f13_fi, f13_fs, f13_ni, f13_ns)) in zip(f13_axes4, f13_panels.items()):
    f13_ax.scatter(f13_df["Fossil_Gen_Change"], f13_df["Fossil_Emp_Change"],
                   marker="o", color="#A64B2A", label="Fossil")
    f13_ax.scatter(f13_df["NonFossil_Gen_Change"], f13_df["NonFossil_Emp_Change"],
                   marker="^", color="#2E6F40", label="Non-fossil")
    f13_ax.plot(f13_xline, f13_fi + f13_fs * f13_xline, "-", color="#A64B2A", linewidth=2, label="Fossil fitted")
    f13_ax.plot(f13_xline, f13_ni + f13_ns * f13_xline, "-", color="#2E6F40", linewidth=2, label="Non-fossil fitted")
    f13_ax.axhline(0, linestyle="--", linewidth=0.8)
    f13_ax.axvline(0, linestyle="--", linewidth=0.8)
    f13_ax.set_title(f13_title, fontsize=10)
    f13_ax.set_xlabel("Change in Generation Share (percentage points)")
    f13_ax.grid(True, alpha=0.3)
    f13_ax.legend(fontsize=8)
f13_axes4[0].set_ylabel("Employment % Change (year-over-year)")
f13_fig4.suptitle("Regression Lines by Category, 2016\u20132025, Figure 4")


DROP-ONE-YEAR CHECK

f13_long["yr"] = f13_long.groupby("NonFossil").cumcount()
f13_long["dGen_x_NonFossil"] = f13_long["dGen"] * f13_long["NonFossil"]
f13_cols = ["dGen", "NonFossil", "dGen_x_NonFossil"]
f13_drop = []
for y in sorted(f13_long["yr"].unique()):
    d = f13_long[f13_long["yr"] != y]
    m = sm.OLS(d["dEmp"], sm.add_constant(d[f13_cols])).fit()
    f13_drop.append((y + 2016, m.params["dGen"], m.pvalues["dGen"]))
    print(y + 2016, round(m.params["dGen"], 3), round(m.pvalues["dGen"], 3))
print("min:", round(min(r[1] for r in f13_drop), 3), "max:", round(max(r[1] for r in f13_drop), 3))
print("any p < .05:", any(r[2] < 0.05 for r in f13_drop))


Appendix C. Analysis Dataset 20 Observations
f13_view = f13_long.copy()
f13_view["Year"] = f13_view.groupby("NonFossil").cumcount() + 2016




f13_view["Category"] = f13_view["NonFossil"].map({0: "Fossil", 1: "Non-fossil"})
f13_view = f13_view[["Year", "Category", "dGen", "dEmp", "NonFossil"]]
print(f13_view.round(3).to_string(index=False))
f13_view.to_csv("analysis_dataset.csv", index=False)







residuals = r4_model.resid
exog = r4_model.model.exog

# 1. Breusch-Pagan test: heteroskedasticity
bp_test = het_breuschpagan(residuals, exog)

# 2. Shapiro-Wilk test: residual normality
sw_test = stats.shapiro(residuals)

# 3. Durbin-Watson test: residual autocorrelation
dw_test = durbin_watson(residuals)

# 4. Breusch-Godfrey test: autocorrelation (one lag)
bg_test = acorr_breusch_godfrey(r4_model, nlags=1)

# 5. Variance Inflation Factor: multicollinearity
vif_results = []

for i, variable in enumerate(r4_model.model.exog_names):
    if variable != "const":
        vif_results.append({
            "Test": "Variance Inflation Factor",
            "Variable": variable,
            "Statistic": variance_inflation_factor(exog, i),
            "P-value": None
        })

# Combine diagnostic test results
diagnostics_table = pd.DataFrame([
    {
        "Test": "Breusch-Pagan",
        "Variable": "Heteroskedasticity",
        "Statistic": bp_test[0],
        "P-value": bp_test[1]
    },
    {
        "Test": "Shapiro-Wilk",
        "Variable": "Residual normality",
        "Statistic": sw_test.statistic,
        "P-value": sw_test.pvalue
    },
    {
        "Test": "Durbin-Watson",
        "Variable": "Autocorrelation",
        "Statistic": dw_test,
        "P-value": None
        },
    {
        "Test": "Breusch-Godfrey",
        "Variable": "Autocorrelation (1 lag)",
        "Statistic": bg_test[0],
        "P-value": bg_test[1]
    }
] + vif_results)

# Round results for presentation
diagnostics_table["Statistic"] = diagnostics_table["Statistic"].round(3)
diagnostics_table["P-value"] = diagnostics_table["P-value"].round(3)

diagnostics_table




print(r4_model.t_test("dGen + Interaction = 0"))
