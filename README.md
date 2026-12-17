<a href="https://felipeft.github.io/"><img src="assets/feitosa-en.svg" width="100%" alt="Felipe Feitosa · Data Engineer"></a>

**English** · [Português](README.pt-BR.md)　 / 　[Portfolio](https://felipeft.github.io/) · [LinkedIn](https://www.linkedin.com/in/felipe-ft/) · [Email](mailto:felipeflw11@gmail.com)

I’m from Ceará, Brazil, and I hold a Computer Engineering degree from the Federal University of Ceará. At Supremus Service, I build software for managing repair jobs. My projects here focus on data engineering.

## If the price changes tomorrow, what did yesterday’s order cost?

That question shaped how I designed [Hungry Foods](https://github.com/felipeft/hungry-foods-erp-database), an ERP database for a fictional food distributor.

In my model, `products.unit_price` holds the current catalogue price. A second field, `order_details.unit_price`, records the price at the time of sale. The discount lives on the same line item. That lets me reconstruct an old bill even after the catalogue changes.

I’ve reviewed all 12 tables through third normal form. I’m now working on the physical design for PostgreSQL.

[View the model](https://github.com/felipeft/hungry-foods-erp-database/blob/main/docs/diagrams/logical-data-model.drawio.png) · [Read the normalisation review](https://github.com/felipeft/hungry-foods-erp-database/blob/main/docs/normalization-review.md)

## Other work

**[SQL Data Warehouse](https://github.com/felipeft/sql-data-warehouse-project)**　·　[Open dashboard](https://app.powerbi.com/view?r=eyJrIjoiOGFkNjQ2ZDctOWE3Ni00MGI2LWJmYWMtYmJiOTZhNzRlYTU3IiwidCI6ImQzOGYwZDk4LWNhZjMtNDMwOS04YzY3LTllNGViNzY3ZTkwYyJ9)  
I started with a SQL Server course project that combines CRM and ERP data. I added a Power BI semantic model and DAX measures to track sales, orders and average order value.

**[Countries Data Pipeline](https://github.com/felipeft/countries-data-pipeline)**  
I wrote a Python pipeline that pages through an API, flattens the JSON with Pandas and produces a CSV for country comparisons.

**[Electrical load identification](https://github.com/felipeft/tcc_nilm_identification)**　·　Undergraduate thesis  
Can you recognise an appliance by its electrical signature? I used Fourier and wavelet transforms to extract features from current and voltage readings, then trained a Random Forest classifier.

I’ve also worked on [late deliveries at Olist](https://github.com/felipeft/Brazillian_e-commerce) and [NBA player stats](https://github.com/felipeft/nba_stat_predictor).
