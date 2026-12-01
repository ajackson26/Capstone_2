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
for state in territories:
    stores = territory_stores[territory_stores['State'] == state]
    print(f"\n{state}: {len(stores)} stores, manager {stores['Territory Manager'].iloc[0]}")
    print(stores[['Store ID', 'Store Location']].to_string(index=False))

Question 2
monthly_revenue = sales.pivot_table(index='Month', columns='State', values='Sale Amount', aggfunc='sum')
monthly_revenue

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

state in territories:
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

Question 6


  



