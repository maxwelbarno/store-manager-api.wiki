USING STORE MANAGER API
================================


Requirements
===============================

1. Postman
2. An internet connection


Registration
==============
1. Using postman POST, enter the URL https://floating-hollows-10589.herokuapp.com/api/v1/register
2. In the tabs, 
* Choose Headers and input Content-Type as KEY and application/json as VALUE. 
* Go to Body tab, click "raw" radio button and choose JSON(application/json) in the drop-down button. 
* Enter your username and password as {"username": "your_username", "password": "your_password"}
* Press the blue Send button and your registration status will pop up in the form below.

Login and Generating Authentication Tokens
============================================
1. Using postman POST, enter the URL https://floating-hollows-10589.herokuapp.com/api/v1/login
2. In the tabs, 
* Choose Headers and input Content-Type as KEY and application/json as VALUE. 
* Go to Body tab, click "raw" radio button and choose JSON(application/json) in the drop-down button. 
* Enter your username and password as {"username": "your_username", "password": "your_password"}
* Press the blue Send button and your login status and Authentication Tokens will pop up in the form below.




Using the Authentication Tokens
==================================
After choosing your request method and inputting your resource API URL e.g https://floating-hollows-10589.herokuapp.com/api/v1/sales, in postman input tabs, do the following;
* choose KEY as Authorization and VALUE starting with Bearer followed by your previously copied token
(e.g Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE1NDAxMjE3MTEsImlkZW50aXR5IjoyLCJuYmYiOjE1NDAxMjE3MTEsImV4cCI6MTU0MDEyMjAxMX0.FOWFA7HIuGz9y9Y56FrNS6S46b5zB2VvWEBkjz74CF)
* Press the blue Send button. The output should pop out as JSON 
  
 Consuming the API
 =================
 
 1. View all sales: GET https://floating-hollows-10589.herokuapp.com/api/v1/sales
 2. View a specific sale order GET https://floating-hollows-10589.herokuapp.com/api/v1/sales/<transaction_id>
 3. View all products: GET https://floating-hollows-10589.herokuapp.com/api/v1/products
 4. Viewing a specific product GET https://floating-hollows-10589.herokuapp.com/api/v1/products/<product_id>
 5. Update a specific products: POST https://floating-hollows-10589.herokuapp.com/update/api/v1/products/<product_id>
 6. Add a product: POST https://floating-hollows-10589.herokuapp.com/api/v1/products
 7. Add a sale: POST https://floating-hollows-10589.herokuapp.com/api/v1/sales
