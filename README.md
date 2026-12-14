Predicting high-value
diamonds for smarter
appraisal decisions
Kristina Zamotaeva | ISOM 835 | Suffolk University | Fall 2026
Summary
This project predicts whether a round-cut diamond has a recorded price of at least $5,000.
The illustrative appraisal manager uses the score to decide which diamonds receive an
additional appraisal before pricing. The model is not an appraisal or authentication tool.
Objectives and results
Identify high-value stones using six physical and quality attributes.
Compare a constant baseline (AP 0.273), carat ranking (0.935), logistic regression (0.990)
and tuned gradient boosting (0.991).
Select a cost-based threshold on independent policy data: 33.0%.
Under the illustrative $20 review cost and $100 expected avoided loss assumptions, the
model yields an estimated $20,887 net benefit per 1,000 stones, versus $19,786 for the
one-carat rule. This is not measured retailer savings.
Dataset
ggplot2 Diamonds, distributed through plotnine. Original records: 53,940; clean records:
53,775. Recorded price is excluded from inputs. There are no observation dates or appraisal
outcomes; this is a held-out historical evaluation, not a prospective test. The notebook loads
the dataset directly from the package, so no separate data download is required. Dataset
attribution: Hadley Wickham, ggplot2; plotnine distribution.
Files
Final notebook
Decision memo
Visualizations
How to run in Colab
Open Google Colab, choose File > Open notebook > GitHub, paste this repository's URL and
select Kristina_notebook.ipynb. Alternatively, download the notebook and open it using
the Upload tab. Choose Runtime > Run all. Missing packages install automatically. The
notebook creates the visualizations folder and a results JSON file. No private data or
credentials are needed.
Tools and transparency
Python, pandas, NumPy, scikit-learn, XGBoost, SHAP , matplotlib and plotnine. AI Assistants
(Claude, ChatGPT and Gemini) assisted with code, debugging, visualizations and written
drafts. The notebook was run, and the reported figures are based on its outputs. The model
and cost scenario require a prospective pilot before operational use.
