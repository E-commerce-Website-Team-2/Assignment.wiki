
## 1. validate(product)
This code checks whether a product is valid and suitable for adding to a database. It takes in a product represented as a dictionary, with several fields. It makes sure that all the necessary fields are present in the dictionary. It also checks that all the values associated with each field are of the correct type. Finally, it checks if a product with the same uniqueId has already been added, and returns a status code indicating the validation result.

## 2. check_response(response,start,rows)

This code checks the response given by the read function and formats it according to the page number and rows requested. It takes in three arguments:
response: The response from the read function
start: the starting index of products (calculated based on page number)
rows: the requested number of products to be returned
It then iterates through the response to create a new list containing 200 plus the number of products, followed by product dicts with the keys uniqueID, name, price and productimage for each product in the range of start and rows. If the page number is invalid, or there are not enough products to fill the requested number of rows, the list is only return 200 plus the number of products.


