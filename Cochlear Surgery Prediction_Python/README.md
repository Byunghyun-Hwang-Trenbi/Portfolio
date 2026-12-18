# 📌 Surgery Forecasting Model: Data Science Internship at Cochlear

*15-week Data Science internship project (Aug–Nov 2026), Master of Data Science, Macquarie University. The code, data and detailed results are confidential and not public. I am happy to walk through the methodology and design decisions in an interview.*

## 📖 Project Overview

- **Goal:** Improve the precision of full-year implant surgery projections and provide a benchmark to support marketing KPI setting and annual target attainment.
- **Challenge:** Patients take a long and non-standard path from lead to surgery, and many leads have not yet converted by the data cutoff (right-censoring), which makes annual forecasting difficult.
- **Scope:** Forecasts first-time surgeries per patient. A bilateral-surgery multiplier (based on the preceding 12 months) converts them to total implant units in the dashboard.

## 🛠️ Approach

The forecast combines a lead model and a funnel model (plus a Weibull conversion-speed model), built separately because the two groups behave differently.

- **Lead model:** Prospective patients acquired through marketing. They respond strongly to campaigns but take longer to reach surgery.
  - **LightGBM + Kaplan-Meier** to estimate conversion probability and correct right-censoring bias among immature leads, since standard LightGBM alone produced high forecast errors.
- **Funnel model:** Candidates already enrolled in care plans. They are barely affected by marketing and convert faster.
  - **LightGBM + CDF-based censoring adjustment** for surgery volume.
  - **Weibull survival model** for stage-level conversion velocity (C-index 0.72), used to rank how quickly patients at each stage are expected to reach surgery.
- **Total forecast:** (Lead forecast + Funnel forecast) × bilateral surgery modifier.

## 🧪 Validation

- **Backtesting:** The forecast origin was shifted one year back, the model was trained only on information available at that point, and its forecast was compared with actual surgeries over the following year.
- **Funnel model:** Monthly point-in-time snapshots (up to six) of active care plans with no recorded surgery.
- **Lead model:** Leads created between a fixed base date and the forecast origin.
- **Results (approximate):** Single-digit forecast errors for the funnel model across regions. The lead model was under 10% in most key markets and under about 14% in all.

## 📊 Deliverable

An interactive **Streamlit dashboard**, deployed within **Snowflake** to meet data governance requirements.

- Filter by market and select a model run (defaults to the latest).
- Adjust the bilateral multiplier and enter future lead targets to simulate surgery volumes in real time, with no live model re-estimation.
- Compare monthly lead targets against actuals; editing one month automatically redistributes the remaining surplus or deficit across later months.
- View quarterly forecasts for the combined, lead and funnel models, and a stage-by-stage view of conversion rates and speed.

## 💡 Lessons Learned

- **Domain knowledge matters as much as technique.** I consulted my supervisor and a marketing representative throughout to understand the lead data before feature engineering.
- **Survival analysis is valuable for forecasting under censoring.** Combining Kaplan-Meier and CDF adjustment with LightGBM fixed the bias that a standard model could not handle.
- **Production requires data engineering.** Packaging the model into a modular app taught me how much pipeline and engineering practice a deployed model needs, and I plan to strengthen this area.

## 🧰 Tools

Python, SQL, Snowflake, LightGBM, Kaplan-Meier / Weibull survival analysis, Streamlit
