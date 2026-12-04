# Capstone_2
EmporiUm

store_sales = pd.read_csv('StoreSales.csv')
store_sales.info()
store_sales.head()

store_detail = pd.read_csv('StoreDetail.csv')
store_detail.info()
store_detail.head()

products = pd.read_csv('Products.csv')
products.info()
products.head()

product_categories = pd.read_csv('ProductCategories.csv')
product_categories.info()
product_categories.head()

customers = pd.read_csv('customer_list.csv', sep='|')
customers.info()
customers.head()

store_sales['Transaction Date'] = pd.to_datetime(store_sales['Transaction Date'], format='%m/%d/%Y')
customers.columns = customers.columns.str.strip()  

territories = ['Maryland', 'Colorado']
territory_stores = store_detail[store_detail['State'].isin(territories)]
category_names = product_categories[['CategoryID', 'Category']].drop_duplicates()

sales = (store_sales
         .merge(territory_stores, on='Store ID', how='inner')
         .merge(products, on='Prod Num', how='left')
         .merge(category_names, on='CategoryID', how='left'))
sales['Month'] = sales['Transaction Date'].dt.to_period('M')
sales['Year'] = sales['Transaction Date'].dt.year
sales['Quarter'] = sales['Transaction Date'].dt.quarter

Question 1
territory_stores[['State', 'Territory Manager', 'Region', 'Region Director']].drop_duplicates()

for state in territories:
    stores = territory_stores[territory_stores['State'] == state]
    print(f"\n{state}: {len(stores)} stores, manager {stores['Territory Manager'].iloc[0]}")
    print(stores[['Store ID', 'Store Location']].to_string(index=False))

Question 2
monthly_revenue = sales.pivot_table(index='Month', columns='State', values='Sale Amount', aggfunc='sum')
monthly_revenue

yearly_revenue = sales.pivot_table(index='Year', columns='State', values='Sale Amount', aggfunc='sum')
print(yearly_revenue)
print('\nYear-over-year change (%)')
print(yearly_revenue.pct_change().mul(100).round(1))
print('\nTotal, all four years')
print(monthly_revenue.sum())
graph:
dolalrs_k = FuncFormatter(lambda value, pos: f'${value/1000:,.0f}K')



fig, ax = plt.subplots(figsize=(13, 5))
for state in territories:
    ax.plot(monthly_revenue.index.to_timestamp(), monthly_revenue[state],
            marker='o', markersize=3, label=state)
ax.set_title('Monthly In-Store Revenue by Territory, 2022-2025')
ax.set_xlabel('Month')
ax.set_ylabel('Revenue')
ax.yaxis.set_major_formatter(dollars_k)
ax.set_ylim(bottom=0)
ax.grid(axis='y', alpha=0.3)
ax.legend()
plt.tight_layout()
plt.show()

Question 3
store_rank = (sales.groupby(['State', 'Store ID', 'Store Location'])['Sale Amount']
              .agg(Revenue='sum', Transactions='count', Average_Sale='mean')
              .reset_index()
              .sort_values(['State', 'Revenue'], ascending=[True, False]))
store_rank['Rank'] = store_rank.groupby('State')['Revenue'].rank(ascending=False).astype(int)
store_rank['Share_of_Territory_%'] = (store_rank['Revenue']
    / store_rank.groupby('State')['Revenue'].transform('sum') * 100)

for state in territories:
    print(f'\n{state}')
    print(store_rank[store_rank['State'] == state].drop(columns='State').to_string(index=False))

Question 4

state_in_territories:
    print(f'\nTop 10 customers: {state}')
    print(top_customers[top_customers['State'] == state].drop(columns='State').to_string(index=False))

Question 5

monthly_trans = {}
monthly_cat_revenue = {}
for state in territories:
    data = sales[sales['State'] == state]
    monthly_trans[state] = data.pivot_table(index='Month', columns='Category', values='Sale Amount',
                                                   aggfunc='count')
    monthly_cat_revenue[state] = data.pivot_table(index='Month', columns='Category', values='Sale Amount',
                                                       aggfunc='sum')
graph:
category_revenue = sales.pivot_table(index='Category', columns='State', values='Sale Amount', aggfunc='sum')
category_revenue = category_revenue.sort_values('Maryland')

ax = category_revenue[territories].plot(kind='barh', figsize=(12, 6),
                                        )
ax.set_title('Revenue by Product Category, 2022-2025')
ax.set_xlabel('Revenue')
ax.set_ylabel('')
ax.xaxis.set_major_formatter(FuncFormatter(lambda value, pos: f'${value/1_000_000:,.1f}M'))
ax.legend(title='Territory')
plt.tight_layout()
plt.show()

Question 6
Recommendations : 
- Textbook sales need to go up, promote textbook by bundles or discount
- create marketing strategies and campaigns for Textbooks sales
- Although Maryland is bigger in size and number of stores, focus on Colorado sales compared to Maryland.


  



