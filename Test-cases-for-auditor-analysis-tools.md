The list of test cases:

# Test cases <a id="#testcases"></a>

1.For a specific productID the list of changedowner should be available along with the timestamp when the physical custody of the goods is changed from one owner to other.

2.When the goods are transferred from farm to logistic, the owner should be changed from farmer to logistics and the timestamp should be 
 captured, changedowner list should be 'nil' at this point.

3.When the goods are transferred from logistics to dairy, the owner should be changed from logistics to dairy and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics along with the timestamp of goods transfer.

4.When the goods are transferred from dairy to logistics, the owner should be changed from dairy to logistics and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy along with the timestamp of goods transfer.

5.When the goods are transferred from logistics to wholesaler, the owner should be changed from logistics to wholesaler and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic along with the timestamp of goods transfer.

6.When the goods are transferred from wholesaler to logistics, the owner should be changed from wholesaler to logistics and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic->>wholesaler along with the timestamp of goods transfer.

7.When the goods are transferred from logistics to retailer, the owner should be changed from logistics to retailer and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic->>wholesaler->>logistics along with the timestamp of goods transfer.

8.




1.On the page there should be following fields available for search-Date and time range filter, ProductID text box and search button.

2.ProductID should be marked mandatory (*)

3.If the ProductID field is not populated and search button is clicked then a message should be displayed on the screen suggesting the 
  ProductID is a mandatory field.

4.On selecting an appropriate date and time and entering an available ProductID for which there has been goods transfer for the given time range and clicking 'search' button, the data should be populated with the correct values.


1.'To date' cannot be smaller than 'From date'.

2.'To date' and 'From date' cannot be a future date

3.'To date' and 'From date' should be a date picker

4. Default 'To date' and 'From date' should be today's date
