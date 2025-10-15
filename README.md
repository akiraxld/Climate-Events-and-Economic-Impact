# Climate-Events-and-Economic-Impact


## Overview
This project analyzes global climate-related natural disasters and their **economic impact**, focusing on distributional properties, seasonal patterns, and pitfalls of short-horizon trend reading. The goal is to inform **risk-aware policy** and resource allocation by combining descriptive statistics with interpretable visuals and time-based summaries.

## Key Insights
- **Mean vs. Median:** Economic damage is **right-skewed**: a few catastrophic events heavily inflate the average, while the median reflects the “typical” case. For risk planning, both metrics matter: median for routine preparedness; mean to keep **tail risk** on the radar. :contentReference[oaicite:1]{index=1}  
- **Seasonality & Event Mix:** Earthquakes appear **frequent across seasons** but typically cause **lower average economic damage** than some less frequent hazards. **Heat waves**, though rarer, can drive **extreme losses**, especially in **autumn**. :contentReference[oaicite:2]{index=2}  
- **Trend Caution:** An “improving” annual trend is **misleading** due to **incomplete data** for the current year and an **anomalously severe** prior year that biases growth-rate baselines. Policy based on such short windows risks **underfunding prevention**. :contentReference[oaicite:3]{index=3}

## Policy & Action Recommendations
1. **Plan for the tails, not just the median.** Budgeting should explicitly account for **low-probability, high-impact** events alongside typical scenarios. :contentReference[oaicite:4]{index=4}  
2. **Heat-wave readiness:** Invest in urban cooling (greenery, shade), early-warning systems, and public awareness. **Autumn heat** can be especially costly yet underappreciated. :contentReference[oaicite:5]{index=5}  
3. **Use complete, multi-year data** for decisions; avoid premature budget cuts based on partial-year snapshots. Even with benign recent data, keep a **“what-if” reserve** for tail risks. :contentReference[oaicite:6]{index=6}  

## Methods (typical notebook flow)
- Data loading and cleaning  
- Descriptive statistics (mean/median, skewness)  
- Visualizations: distributions, seasonality, event mix vs. damage  
- Time windows: YoY/rolling summaries; **incomplete-year guardrails**  
- Decision notes: how analytics map to **budgeting and preparedness**

## Repository Structure (suggested)
