Uber Demand & Supply Discrepancy Analysis 🚖📊

📌 Project Summary
In the ride-hailing industry, maintaining a balance between rider demand and driver supply is critical. This project conducts an **Exploratory Data Analysis (EDA)** using Python on Uber ride request data to uncover systemic operational bottlenecks where supply fails to meet demand.

When a user sees "No Cars Available" or faces a driver cancellation, it represents a failure in supply elasticity—resulting in immediate revenue loss and customer churn. This analysis identifies exactly **when**, **where**, and **why** these gaps occur, providing data-driven strategies to optimize driver distribution.

---

🛠️ Tech Stack & Project Files
* **Language:** Python 3.x
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook
* **Key Files:**
  * `Python_project.ipynb` - Core analysis script and data cleaning.
  * `python_project.html` - Static web-viewable version of the completed notebook.
  * `Uber Request Raw Data.csv` - Raw dataset consisting of 6,700+ ride request logs.

---

📊 Key Insights & Visualizations

The analysis reveals a severe **58% overall supply-demand gap** driven entirely by temporal and geographical bottlenecks. The problem is dual-sided:

1. The Morning Rush: High Driver Cancellations (City ➔ Airport)
During morning peak hours (**5 AM - 10 AM**), there is a massive spike in requests from the City to the Airport. However, a significant portion of these trips are cancelled by drivers, likely due to the prospect of long wait times or an empty return trip from the airport back to the city.

<img src="visualizations/output_51_0.png" width="40%">

2. The Evening Rush: Severe Vehicle Shortage (Airport ➔ City)
During evening peak hours (**5 PM - 10 PM**), flight arrivals cause a massive surge in demand from the Airport to the City. Here, the primary issue is **"No Cars Available"** as there are simply not enough drivers stationed at or heading to the airport hub to fulfill the influx of incoming flights.

<img src="visualizations/output_58_0.png" width="40%">

---

🚀 Strategic Recommendations

Based on the operational bottlenecks identified, Uber can bridge this supply gap and unlock unexploited revenue through three core data-driven strategies:

1. **Targeted Driver Incentives:** Introduce peak-hour completion bonuses for drivers in the city during morning hours to directly lower cancellation rates.
2. **Airport Return-Trip Prioritization:** Create a "forward dispatch" or seamless queue priority structure for drivers who make airport drops during the evening, ensuring they immediately get a return fare back to the city.
3. **Surge Pricing Optimization:** Dynamically adjust evening surge multipliers at airport hubs to pull peripheral supply toward high-demand airport zones, increasing overall driver earnings and consumer retention.

---

🏁 Conclusion
Customer demand for Uber services remains highly robust, representing a massive profit opportunity. By solving these operational distribution issues rather than focusing on general driver acquisition, Uber can maximize company profitability, increase driver satisfaction, and significantly reduce customer churn.
