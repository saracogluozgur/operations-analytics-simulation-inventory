# Operational Analytics: Queue Simulation and Inventory Policy Analysis

## Overview
This project applies operational analytics methods in Python to solve two business problems.  
Part A analyzes a service system with time-varying demand using queue simulation and staffing optimization.  
Part B studies inventory management using ABC analysis, EOQ, reorder point calculations, periodic review logic, and a supplier scenario comparison.

## Project Structure
- `Op Analytics_Ozgur Saracoglu.ipynb` — main notebook with the full analysis
- `orderbook.xlsx` — Excel workbook containing inventory simulation outputs for 10 SKUs

## Objectives
The project aims to:
- evaluate queue performance under changing demand conditions
- measure waiting time, rejection rates, and utilization
- test a better staffing schedule under operational constraints
- classify products using ABC analysis
- compare inventory policies and service-level trade-offs
- assess a supplier switch scenario for a key item

---

## Part A: Queue Simulation and Staffing Analysis

### Problem
The first part models a service operation with strong hourly demand fluctuations.  
The system includes:
- 11 one-hour time slots per day
- changing arrival rates across the day
- limited queue capacity
- balking when the queue is full
- reneging after 15 minutes of waiting
- variable staffing capacity by time slot

### Method
The simulation is built in **Python** using **SimPy**.  
A custom variable-capacity resource is used so staffing can change throughout the day.  
The model tracks queue length, waiting time, utilization, served customers, and rejected customers.

### Key Findings
- Demand variability is highest during lunch and evening peak periods.
- The baseline system performs worst between **17:00 and 19:00**, where queue pressure and rejection are highest.
- A feasible improved staffing schedule is identified:

`[2,2,3,1,1,1,1,2,3,1,1]`

### Improvement vs Baseline
Using the improved schedule:
- rejection rate decreases from **8.425%** to **1.860%**
- weighted waiting time decreases from **4.757** to **2.748 minutes**
- served customers per day increase from **152.39** to **162.48**
- net daily impact improves by **+€70.63** with no additional labor cost

### Interpretation
The results show that better allocation of staff across peak hours can materially improve service performance without increasing total staffing hours.

---

## Part B: Inventory Analysis

### Problem
The second part focuses on inventory decisions for snack products.  
The analysis examines how to reduce inventory costs while maintaining a target service level.

### Method
This section includes:
- **ABC analysis** to identify the most important SKUs by revenue contribution
- **EOQ** calculations
- **Reorder point / reorder level** analysis
- **Periodic review target level** calculations
- supplier comparison for a major product

The `orderbook.xlsx` file contains simulation-related outputs across **10 SKU sheets**.

### Key Findings
- The A-items are:
  - **Frikandel**
  - **Mexican Specialty**
  - **Dutch Bitterballs**
  - **Meat Skewer**

- The current inventory policy appears cost-heavy.
- EOQ and reorder policy calculations suggest meaningful cost reduction potential while targeting a **95% service level**.
- In the supplier comparison for **Frikandel**, the results indicate lower expected inventory cost with **OLI**, despite a higher unit material cost.

### Recommendation
The analysis supports switching to **OLI** for Frikandel, while monitoring realized service performance and quality outcomes.

---

## Tools and Libraries
This project uses:
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SimPy
- Statistics / math libraries

## Skills Demonstrated
- discrete-event simulation
- queueing analysis
- staffing optimization
- KPI evaluation
- ABC inventory classification
- EOQ and reorder policy modelling
- business interpretation of operational results

## How to Run
1. Open the notebook in Jupyter Notebook or JupyterLab.
2. Make sure the required Python packages are installed.
3. Keep `orderbook.xlsx` in the same folder as the notebook.
4. Run the cells in order.

## Author
**Ozgur Saracoglu**
