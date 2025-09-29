# Azure Cost Optimization Dashboard
This is a **Power BI dashboard project** that simulates Azure cloud resource costs and provides insights to optimize spending.

## Project Overview
- Simulated Azure resource tracking using sample data ("azure_cost_data.csv")
- Built a **Power BI dashboard** to visualize:
  - Total cost
  - Average daily cost
  - Highest daily cost
  - Cost by resource type (VM, Storage, Database, AppService)
  - Daily cost trends
- Interactive **slicers** for ResourceType and Date
- Recommendations for cost optimization based on visual insights
  
## Dashboard Visuals
1. **Cards:** Total Cost, Average Daily Cost, Highest Daily Cost
2. **Charts:**  
   - Stacked Bar Chart → Cost by ResourceType  
   - Pie Chart → Percentage Cost by ResourceType  
   - Line Chart → Daily Cost Trend
3. **Slicers:** ResourceType (List), Date (List)
4. **Recommendations:** Text box summarizing optimization suggestions
 
## How to Use
1. Open "AzureCostDashboard.pbix" in **Power BI Desktop**  
2. Load the CSV file ("azure_cost_data.csv") if not already included  
3. Use slicers to filter by resource or date  
4. Analyze charts and cards to identify cost optimization opportunities

## Recommendations
- VMs are the highest cost → consider rightsizing or shutting down idle VMs  
- Storage costs are high → move rarely used data to cheaper tiers  
- Database costs spike → investigate heavy usage on certain days
  
## Optimization Steps
This dashboard helps identify cost optimization opportunities in Azure resources. Based on the visualizations:
1. **Virtual Machines (VMs)**  
   - VMs are often the highest cost resource  
   - **Optimization:** Consider rightsizing VMs, shutting down idle or underutilized VMs, or using reserved instances  
2. **Storage**  
   - Storage costs can accumulate for unused or infrequently accessed data  
   - **Optimization:** Move rarely used data to cheaper storage tiers, delete obsolete data, or enable auto-tiering  
3. **Database / App Services**  
   - Database or AppService costs may spike on certain days
   - **Optimization:** Investigate high-usage periods, scale down when possible, or optimize queries and workloads

  **Note:** The dashboard itself shows trends and distribution of costs; the above actions are recommended steps based on insights from the charts.

## Files
- "AzureCostDashboard.pbix" → Power BI dashboard file  
- "azure_cost_data.csv" → Sample data file


