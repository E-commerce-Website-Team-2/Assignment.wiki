
## 1. details(productId)
This function is used to get the product description associated with a particular product ID. It first checks whether the product exists in the local database first, and if so, it will return the corresponding product description. If not, then it makes an API call to an external search engine to find out the product description associated with the provided product ID and returns the response.

## 2. product_encoding(product):
This function, product_encoding, takes an argument called product which is a dictionary with keys uniqueId, name and productDescription and returns a status code. It first uses the SentenceTransformer from the HuggingFace library to obtain the BERT mean-token embeddings for both the product name and product description and stores them as separate variables: name_embeddings and product_embeddings. Then it creates a new dictionary and stores the relevant data in it - the uniqueID of the product and the respective embeddings. Finally it calls the writeEncoding function and passes the newly created dictionary as the argument. The return value of this function will be the status code returned by the writeEncoding function.


## 3. products()
The above code is a def products(): function which takes that takes input in form of a list of product dictionaries and checks if they can be written to the database. This function does the following:
Checks for valid input by calling the validate() function for each product dictionary.
If the validation returns successful, it calls the write() function to write the products to the database.
If there was an update required, it calls the product_encoding() function which will encode the product information into a single JSON object for easier access.
If a product encounters an error, it stores the error in a variable depending on the type of error.
Then, the function returns the total number of new products, products updated, missing features and failures due to the database.


