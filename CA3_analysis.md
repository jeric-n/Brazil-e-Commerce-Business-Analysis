# CA3 Data Analysis

This document details the analysis of the e-commerce dataset for the CA3 project.

## Task 1: Data Integration

I started by loading all the individual datasets into pandas DataFrames. Then, I merged them into a single DataFrame. The final merged DataFrame contains information about orders, order items, products, customers, and sellers.

## Task 2: Data Transformation

In this task, I cleaned and transformed the merged data to prepare it for analysis. The key steps included:
- Handling missing values: I dropped rows with missing `order_delivered_customer_date` values, as this is crucial for delivery analysis.

  **Reasoning for Dropping Rows:** The `order_delivered_customer_date` is a critical feature for analyzing logistics and shipping performance. Without this date, it's impossible to calculate the actual delivery time or determine if an order was late. Imputing this value (e.g., using the mean or median) would involve guessing the delivery date, which would introduce significant bias and lead to inaccurate conclusions about delivery performance. Since the number of affected rows was small (approximately 2.1% of the dataset), dropping them was the most reliable method to ensure the integrity of the logistics analysis.
- Converting data types: I converted all date-related columns to datetime objects.
- Feature engineering: I created new columns for `delivery_time`, `estimated_delivery_time`, and `delivery_lateness` to help with the logistics analysis.
- The cleaned data was saved to `cleaned_ecommerce_data.csv`.

## Task 3: Exploratory Data Analysis

### a. What is the concentration of orders by state?

![Concentration of Orders by State](orders_by_state.png)

**Observations:**
The vast majority of orders are concentrated in the state of São Paulo (SP), followed by Rio de Janeiro (RJ) and Minas Gerais (MG). This suggests that the company's main customer base is in the southeast region of Brazil.

### b. What is the concentration of customers by state?

![Concentration of Customers by State](customers_by_state.png)

**Observations:**
Similar to the order concentration, the customer concentration is also highest in São Paulo (SP), Rio de Janeiro (RJ), and Minas Gerais (MG).

### c. What is the number of orders per month over the years?

![Number of Orders per Month Over the Years](orders_over_time.png)

**Observations:**
There is a clear upward trend in the number of orders over the years, indicating significant growth in the business. The number of orders peaked in late 2017 and early 2018.

### d. Are there any seasonality in the orders?

![Seasonality of Orders](order_seasonality.png)

**Observations:**
There appears to be some seasonality in the orders, with peaks in August and November. The lowest number of orders is typically in December and January. The peak in November could be related to Black Friday sales.

### e. What are the best selling product categories?

![Top 20 Best Selling Product Categories](top_product_categories.png)

**Observations:**
The best-selling product categories are `bed_bath_table`, `health_beauty`, `sports_leisure`, `furniture_decor`, and `computers_accessories`. This indicates a strong market for home goods, personal care, and electronics.

### f. What are the most popular items on the marketplace?

![Top 20 Most Popular Products](top_products.png)

**Observations:**
The plot shows the top 20 most popular products by the number of orders. The product IDs are shown on the x-axis. To get more insights, we would need to map these product IDs to their names and descriptions.

### g. How is the freight value (shipping cost) at each seller state?

![Average Freight Value by Seller State](freight_by_seller_state.png)

**Observations:**
The average freight value varies significantly by seller state. States in the North and Northeast regions, such as Roraima (RO) and Ceará (CE), have the highest average freight values. This is likely due to the longer shipping distances to the main customer hubs in the Southeast.

### h. What is the relationship between price and freight_value?

![Price vs. Freight Value](price_vs_freight.png)

**Observations:**
There is a positive correlation (0.41) between price and freight value, which is expected. However, the relationship is not perfectly linear, and there is a wide spread of freight values for items at similar price points.

### i. Do more expensive items cost more to ship?

![Average Freight Value by Price Range](price_range_vs_freight.png)

**Observations:**
Yes, more expensive items generally cost more to ship. The average freight value increases with the price range. This could be due to a combination of factors, including insurance costs and the fact that more expensive items may be larger or heavier.

### j. What is the relationship between product weight/volume and freight value?

![Product Weight vs. Freight Value](weight_vs_freight.png)
![Product Volume vs. Freight Value](volume_vs_freight.png)

**Observations:**
There is a strong positive correlation between both product weight (0.61) and volume (0.58) and freight value. This is a primary driver of shipping costs.

### k. What is the distribution of price across the top 5 product categories?

![Price Distribution Across Top 5 Product Categories](price_distribution_top5_categories.png)

**Observations:**
The price distribution varies across the top 5 product categories. `health_beauty`, `computers_accessories`, and `sports_leisure` have a wider price range and higher median prices compared to `bed_bath_table` and `furniture_decor`.

## Task 4: Strategic Insights

### 1. The Seller Economy

![Lorenz Curve of Seller Revenue Distribution](seller_revenue_distribution.png)

**Analysis:**
The Lorenz curve shows a significant inequality in revenue distribution among sellers. The analysis reveals that:
- The top 1% of sellers generate 25.79% of the total revenue.
- The top 10% of sellers generate 67.02% of the total revenue.
- The top 50% of sellers generate 96.70% of the total revenue.

This indicates a "long tail" marketplace where a small number of top sellers dominate the revenue, while a large number of smaller sellers contribute a small fraction of the total revenue.

### Revenue Distribution by Seller Quantile

![Revenue Distribution by Seller Quantile](seller_revenue_by_quantile.png)

**Analysis:**
This bar chart provides a more direct view of the revenue concentration by grouping sellers into quantiles. It clearly shows that the top 1% of sellers generate the largest portion of revenue, followed by the next 9% (1%-10% group). The revenue from the 10%-50% group is substantial, but the contribution from the bottom 50% of sellers is comparatively small. This visualization reinforces the insight from the Lorenz curve, highlighting the significant revenue inequality in the marketplace.

**Recommendation:**
The company could pursue a dual strategy:
- **Support Top Sellers:** Provide dedicated account managers, premium support, and marketing opportunities to the top sellers to help them grow further and maintain their loyalty.
- **Empower Smaller Sellers:** Create programs to help smaller sellers grow their business. This could include educational resources, marketing tools, and a tiered fee structure that rewards growth.

### 2. Logistics and Shipping Performance

![Distribution of Delivery Lateness (in days)](delivery_lateness_distribution.png)
![Average Delivery Lateness by Customer State](lateness_by_state.png)

**Analysis:**
The good news is that, on average, orders are delivered 12 days *before* the estimated delivery date. This is indicated by the negative mean of the `delivery_lateness`.
However, there is a wide distribution of delivery times, with some orders being delivered very late. The analysis by state shows that some states in the North and Northeast (e.g., AL, MA, SE) have a higher average lateness (though still arriving before the estimated date on average).

**Recommendation:**
The company is generally meeting its delivery promises, which is excellent. To further improve:
- **Refine Delivery Estimates:** The delivery estimates seem overly conservative. The company could use the collected data to provide more accurate (and shorter) estimated delivery times, which could be a competitive advantage.
- **Investigate Outliers:** The company should investigate the orders with very long delivery times to identify the root causes and address them. This could involve working with specific carriers or improving logistics in certain regions.
- **Focus on Problematic Regions:** While the average lateness is negative, the company could focus on improving logistics in the states with the highest lateness to provide a more consistent customer experience.

### 3. High-Value Customer Analysis

![Top 5 Categories in Top 5 States](top_categories_in_top_states.png)

**Analysis:**
The top 5 states by total sales revenue are SP, RJ, MG, RS, and PR. For these states, the most purchased product categories are consistently `bed_bath_table`, `health_beauty`, `sports_leisure`, `furniture_decor`, and `computers_accessories`.

**Recommendation:**
**Targeted Marketing Campaign for São Paulo (SP):**
Given that São Paulo is the largest market by a significant margin, a targeted marketing campaign in this state could have a high ROI. The campaign could focus on the top-selling categories:
- **Campaign Theme:** "Upgrade Your Home and Lifestyle with [Company Name]"
- **Channels:** Use a mix of online advertising (social media, search engines) and local partnerships (e.g., with local influencers or businesses in São Paulo).
- **Promotions:** Offer special discounts or bundles for products in the `bed_bath_table`, `health_beauty`, and `furniture_decor` categories. For example, a "Home Makeover" package or a "Personal Wellness" kit.
- **Messaging:** Tailor the messaging to the urban lifestyle of São Paulo, emphasizing convenience, quality, and the latest trends.