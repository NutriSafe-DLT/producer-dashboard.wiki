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

5.When the goods are transferred from logistics to retailer, the owner should be changed from logistics to retailer and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic along with the timestamp of goods transfer.

6.When the goods are transferred from retailer to customer, the owner should be changed from retailer to customer and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistic->>dairy->>logistic->>retailer along with the timestamp of goods transfer.





1.'To date' cannot be smaller than 'From date'.

2.'To date' and 'From date' cannot be a future date

3.'To date' and 'From date' should be a date picker

4. Default 'To date' and 'From date' should be today's date
