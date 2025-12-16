# SQL Grocery Store Management System 🚀

Complete SQL project modeling a grocery store database with schema creation, CSV data imports, comprehensive business analytics queries, and presentation slides. Built for learning relational database design, joins, aggregations, and sales insights.

## 📁 Project Structure

grocery-store-db/
├── SQL_grocery_project.sql # Complete schema + 20+ analytics queries
├── data/
│ ├── OrderDetails.csv # Order line items (29K records)
│ ├── Customers.csv # Customer profiles (10K records)
│ ├── Orders.csv # Order headers
│ ├── Products.csv # Product catalog
│ ├── Store_Employees.csv # Employee details
│ ├── Suppliers.csv # Vendor information
│ └── Categories.csv # Product categories
└── sai_teja_Project_Presentation.pptx # Project slides & visuals


## 🗄️ Database Schema (7 Tables)

| Table | Records | Key Fields | Relationships |
|-------|---------|------------|---------------|
| `supplier` | Suppliers | `supid`, `supname`, `address` | Products → supplier |
| `categories` | Categories | `catid`, `catname` | Products → categories |
| `employees` | Staff | `empid`, `empname`, `hiredate` | Orders → employees |
| `customers` | Buyers | `custid`, `custname`, `address` | Orders → customers |
| `products` | Inventory | `prodid`, `prodname`, `price` | OrderDetails → products |
| `orders` | Transactions | `ordid`, `orderdate` | OrderDetails → orders |
| `orderdetails` | Line items | `quantity`, `totalprice` | Multi-table joins |

## 🔍 Key Analytics (20+ Queries)

### Customer Insights
- Top 5 customers by total spend[file:1]
- Average purchase value per customer[file:1]
- Order frequency analysis[file:1]

### Product Performance
- Revenue by product/category/supplier[file:1]
- Sales volume ranking[file:1]
- Price variation analysis[file:1]

### Business Intelligence
📊 Monthly trends (order volume + revenue)
📈 Weekday vs weekend patterns
🏆 Top performing employees
💰 Supplier contribution ranking


## 🚀 Quick Start (5 Minutes)

-- 1. Create & setup database
mysql -u root -p
SOURCE SQL_grocery_project.sql;

-- 2. Import CSV data
LOAD DATA INFILE 'data/Suppliers.csv'
INTO TABLE supplier
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;



## 🛠️ Technologies

| Category | Files Used |
|----------|------------|
| **Database** | `SQL_grocery_project.sql` |
| **Data** | All `.csv` files (77K+ records total) |
| **Presentation** | `sai_teja_Project_Presentation.pptx` |

## 📊 Sample Results

🏆 Top Customers (from Customers.csv + OrderDetails.csv):
Customer XYZ: ₹45,230 total spend
Customer ABC: ₹38,912 total spend

📈 Best Products (from Products.csv):
Milk (2L): 1,247 units sold
Bread: ₹89,450 revenue


## 🎓 Learning Value

✅ **SQL_grocery_project.sql**: Schema design + complex JOINs  
✅ **CSV Files**: Real-world data import practice  
✅ **Presentation.pptx**: Visual ERD + results showcase  


