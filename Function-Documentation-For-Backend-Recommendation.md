## 1. encode_bert()

This code uses sentence-transformers and TFAutoModel from the transformers library to encode the products table from a database. First, the code reads in all necessary columns from the products table and creates a dataframe. Then, it combines the name and product description of each product into one string (text column).

The code then creates a Dataset object from this dataframe, and initializes the tokenizer and model with the checkpoint it wants to use (model_ckpt). Then, it uses the get_embeddings() function to get an array of the embeddings for each row in the dataframe.

Finally, the code adds an index that can be used to quickly find similar items using FAISS, and saves the dataset object to a .pkl file for future use.

## 2. cls_pooling(model_output)

This code defines a function, cls_pooling, which takes a model output as input and returns the last hidden state of the model with the shape of (1, 0). This function can be used in models such as BERT for text classification.

## 3.get_embeddings(text_list,tokenizer,model)

The code above is a function to get embeddings of a text. It takes three arguments: text_list containing one or multiple texts, tokenizer a Sentence-Transformers tokenizer object, and model a Sentence-Transformers model object. First it uses the provided tokenizer to encode the text into a tensor format, then it passes the encoded tensor to the specified model to get the output. Finally, it returns the pooled output of the model's last hidden state, which will be used as the embeddings of the given texts.