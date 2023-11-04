**Data Summary:**

+ ***Customer -*** Customer ID, Customer Name, email, phone, address
+ ***Address -*** HouseNo, Street, City, State, Pin Code
+ ***Cart -*** Product ID, Product desc, Number of items, Price
+ ***Payment -*** Payment ID, Order Id, Payment Method, Amount Paid, Payment Status
+ ***Admin -*** Admin ID, Customer Name, email, password, password
+ ***Inventory -*** Inventory ID, Inventory Name, Supplier ID, Maximum Stock Level, Maximum Stock Level, Stock Details
+ ***Add Products -*** Product ID, Product Name, Price Brand Name, Product Quality
+ ***Edit Products -*** Product ID, Product Name, Price Brand Name, Product Quality
+ ***Orders -*** Order Id, Number of Orders, Number of orders out for  delivery, Number of items
+ ***Order History -*** Order ID, Order Date, Number of Items, Total Prices

 ***ER Diagram:***

![Data Management](https://github.com/srilakshmijonnala/GDP-Group4/assets/123008514/59fbf8a5-a899-4cf5-b57a-f87a4d6db4d7)

***Initial Data Security Plans:***

+ Secure logins, define user access based on role (e.g., customer, admin).
+ Encryption of data during storage and transfers.
+ Ensure secure transactions and handle payments carefully.
+ Ensure safe app-server interaction.

***Mapping of Functional Requirements to Data Storage:***

+ Customer registration and login details will be stored in the Customer table.
+ Address information will be stored in the Address table, linked with the Customer table.
+ Cart data will be managed in the Cart table, associated with the Customer table.
+ Payment records will be stored in the Payment table, linked to the Order ID.
+ Admin credentials for secure access will be stored in the Admin table.
+ Inventory and product details will be maintained in the Inventory and Product Management tables.
+ Order specifics will be recorded in the Order table, while historical data will be stored in the Order History table, both tied to the Customer and Order table for tracking purposes.
![Data Management (1)](https://github.com/srilakshmijonnala/GDP-Group4/assets/123102347/b057e0d0-056e-48a0-94ea-c40aad7e8964)
