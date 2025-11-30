# 📘 SQL Portfolio Project – Online Book Store Analysis  
A complete end-to-end SQL project built using **PostgreSQL**, performing data cleaning, table creation, importing CSV data, and executing 20+ business-oriented queries ranging from beginner to advanced.


## 📂 Dataset Used  
The project uses **3 CSV files** (Page 2 of the project brief):

- **Books.csv** → Contains book details (Book_ID, Title, Author, Genre, Price, Stock)  
- **Customers.csv** → Contains customer demographics (Customer_ID, Name, Email, Phone, City, Country)  
- **Orders.csv** → Contains order transactions (Order_ID, Customer_ID, Book_ID, Quantity, Order_Date, Total_Amount)

Common Keys:  
- `Book_ID` connects Books ↔ Orders  
- `Customer_ID` connects Customers ↔ Orders  



## 🛠 Tools & Technologies  
- **PostgreSQL** (Main database)  
- **pgAdmin4** (Query execution & data view)  
- **SQL Joins, Aggregations, Group By, Having, CTEs**  
- **CSV Import using \\COPY command**

---

 📌 Project Objective  
To analyze book sales, customer behavior, revenue, stock utilization, and high-value ordering patterns using SQL queries.

---

 🔍 SQL Tasks & Business Questions Solved  
 **Basic Queries** (Page 3)  
1. Retrieve all books in the *Fiction* genre  
2. Find books published after 1950  
3. List all customers from Canada  
4. Show orders placed in November 2023  
5. Retrieve the total stock of books available  
6. Most expensive book details  
7. Customers who ordered more than 1 quantity  
8. Orders where total amount exceeds $20  
9. List all genres available  
10. Book with the lowest stock  
11. Total revenue generated

 **Advanced Queries** (Page 4)  
1. Total books sold per genre  
2. Average price of Fantasy books  
3. Customers with at least 2 orders  
4. Most frequently ordered book  
5. Top 3 most expensive Fantasy books  
6. Total quantity sold by each author  
7. Cities where customers spent over $30  
8. Customer who spent the most  
9. Stock remaining after all orders (Inventory check)



 📊 Key Insights (Summary)
(Full details in the Insights section below)

- Fiction & Fantasy are among the most purchased genres  
- Multiple books share the highest order frequency (4 orders each)  
- A few authors consistently rank high in total sales volume  
- Several customers have spent significantly more than $30, distributed across major cities  
- Many books still have high remaining stock → low demand  
- Total revenue is primarily driven by mid-priced books  
- Some books have zero orders → dead stock  



