## 1. check_table(table)

This code checks if a specified table exists in the provided database. It creates a connection to the database, executes a query to check if the table exists and returns the result of this check as a boolean.

## 2. check_id(productId,table)

The code check_id(productId,table) is used to check if the given productId exists in the given table. It does this by querying the products table with the given productId as argument and returns a status code of 201 (exists) or 200 (doesn't exist).

## 3. category_present(category,table)

This code is used to check if a category exists in the specified table. It creates a database connection, sets up the SQL statement parameters and then executes the query. It fetches the query results and returns 'true' or 'false' depending on whether the category exists or not.

## 4. category_level_2_present(category1,subCategory,table)

This code checks to see if a given category, or sub-category is present in the specified table. It takes in a category name, (optionally a sub-category name) and a table name as parameters. It then creates a database connection and executes a query to check if the category is present in the table. The returned value of the query is a boolean value which determines if the category was found or not.

## 5. database_connection(db_name)

This code defines a function database_connection() that takes a string containing the name of a PostgreSQL database as an argument, connects to that database and returns a connection object to it. This connection object can then be used to execute SQL queries on the database.

## 6. read(table ,fields ,condition = {} , order = 0 ,check = 0)

This code defines the function read() which is used to read data from a database. It takes in the arguments table, fields, condition, order and check. The argument table represents the name of the table in the database from where data needs to be read. fields represent the fields (columns) of the table that need to be retrieved. condition is an optional argument which can be used to specify conditions for obtaining only specific data. order is an optional argument used to specify any ordering for the result. check is an optional argument and if set to 1, indicates that the condition should check for values present in an array or list.

The function sets up a query based on the arguments passed in, opens a connection to the database and runs the query. It then returns the result of the query which can be used for further processing.

## 7. write(product,field,table,update)

This code is used to write data into a database. Specifically, it writes a product and the accompanying fields into a database table (specified by table) with the given field names (specified in the field argument). It also checks if an update is required (as indicated by the update parameter) and then updates the database accordingly. Lastly, it checks if the entered product contains the required fieldset (specified by required) and returns an error code if not. The database connection is set up using the database_connection function call, and the data is written as an SQL statement via the sql module.

## 8. write_category_level_1(category,table,field)

This code is used to write data to the database table "products" or "category". It takes in a list of parameters, such as the product name, price, product image, etc., and makes sure that the parameters are valid before entering them into the database. You can use it to add a new row to the table or update an existing one. In addition, it contains logic for differentiating between single-level and two-level categories and setting up the category ids. Finally, it has some error handling built in so if a wrong parameter type is passed, it will return an error code.

## 9. write_category_level_2(category1,subCategory,table)

write_category_level_2() takes three parameters- category1, subCategory and table as input and checks if the category already exists or not. If not, it creates a new entry in the specified database with the given parameters.

## 10. writeEncoding(encoding,table)

This code is used to write a new row into the encoding table. It takes an encoding dictionary as an input parameter, which contains the unique ID, name encoding and product encoding of the product. It then creates a table called 'encoding' if it does not exist, and inserts the given data into the encoding table. The foreign key constraint is then set up to ensure the unique ID matches with the uniqueID in the products table.

## 11. writeEncoding_vectorizer(encoding,table)

The function writeEncoding_vectorizer is used to write encoded data from a given table into a PostgreSQL database. It first creates the table with the field names uniqueid, name_encoding, and product_encoding, all of which are stored as an array of decimal numbers.

The function than inserts the encoded data, which includes a uniqueID as well as two encoding fields, one for names and one for products, into the database. These encoded values can be retrieved and used later on, to compare products or perform semantic matching. Finally, once the insert operation is finished, the database connection is closed, and the function returns a success message (code 200).