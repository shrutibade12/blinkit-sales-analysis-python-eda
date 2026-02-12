
# 🛒 Blinkit Sales & Performance Analysis

_Using Python-based data analytics, the raw transactional dataset of Blinkit Sales was transformed into actionable business insights that support inventory optimization, outlet strategy, and revenue growth decisions._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-engineering--preparation">Data Engineering & Preparation</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#insights">Insights</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project delivers an end-to-end retail performance analysis of Blinkit using Python-based data analytics. The objective was to transform raw transactional data into structured business intelligence to evaluate:
- Revenue drivers
- Product performance
- Outlet efficiency
- Customer satisfaction
- Operational optimization opportunities

The analysis combines data cleaning, KPI engineering, segmentation, and visual analytics to support strategic retail decision-making.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Blinkit operates in a high-volume retail environment where performance varies by:
- Product category
- Outlet size
- Outlet location
- Establishment year
- Customer preferences

Management requires clarity on:
- Which factors drive total sales?
- Which outlet types generate higher revenue?
- How does product fat content influence purchasing?
- Are older outlets performing better than newer ones?
- How satisfied are customers across segments?

This project answers those questions using structured exploratory and KPI-driven analysis.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- CSV files located in `/data/` folder (blinkit_data)

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python
- Pandas (Data Cleaning & Aggregation)
- Matplotlib & Seaborn (Data Visualization)
- Jupyter Notebook

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
blinkit_sales_python/
│
├── README.md
├── .gitignore
├── blinkit_sales_documentation.pdf
│
├── python/                              # Jupyter notebook
│   └──blinkit_sales_python_file.ipynb
```

---
<h2><a class="anchor" id="data-engineering--preparation"></a>Data Engineering & Preparation</h2>

Before analysis, the dataset was standardized to ensure accuracy and consistency.

- Data Cleaning Steps:
 - Identified and handled missing values
 - Standardized categorical inconsistencies (e.g., Fat Content labels)
 - Validated data types
 - Removed duplicate records
 - Created aggregated metrics for KPI calculations


---
<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

- Revenue concentration exists in specific item categories.
- Medium and Large outlets outperform smaller outlets.
- Certain location tiers contribute disproportionately to total sales.
- Product segmentation reveals structured buying behavior.
- Sales patterns suggest operational scalability advantages for mature outlets.

---
<h2><a class="anchor" id="insights"></a>Insights</h2>


**🔹 1. Sales by Fat Content**
- Segmented sales between Low Fat and Regular items.

- Insight:
 - Fat content categorization influences revenue contribution and reflects customer health-oriented preferences.

**🔹 2. Sales by Item Type**
- Identified top revenue-driving product categories.

- Business Impact:
 - Supports assortment optimization and promotional planning.

**🔹 3. Outlet Size vs Revenue**
- Analyzed performance across Small, Medium, and Large outlets.

- Insight:
 - Outlet size directly correlates with revenue capacity, indicating scale advantage.

**🔹 4. Sales by Outlet Location Type**
- Evaluated revenue distribution across geographic tiers.

- Business Relevance:
 - Helps prioritize expansion and marketing investments.

**🔹 5. Sales by Establishment Year**
- Assessed lifecycle performance of outlets.

- Insight:
 - Older outlets demonstrate stable revenue patterns, suggesting maturity advantage.

**🔹 6. Customer Rating Analysis**
- Measured average satisfaction across product categories.

- Business Implication:
 - Consistent ratings indicate steady customer experience.


---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

**1️⃣ Inventory Optimization**
- Increase stock allocation for top-performing categories.

**2️⃣ Outlet Expansion Strategy**
- Prioritize expansion in high-performing location tiers.

**3️⃣ Performance Benchmarking**
- Use high-performing outlets as operational benchmarks.

**4️⃣ Data-Driven Promotions**
- Launch category-specific campaigns based on revenue contribution.

**5️⃣ Advanced Analytics Next Step**
- Implement predictive modeling to forecast sales trends and identify churn risk.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Shruti Bade**    
📧 Email: shrutibade12@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/shruti-bade)  