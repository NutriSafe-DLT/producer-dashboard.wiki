The list of test cases:

# Test cases <a id="#testcases"></a>

1.For a specific productID the list of changedowner should be available along with the timestamp when the physical custody of the goods is changed from one owner to other.

 a.When the goods are transferred from farm to logistic, the owner should be changed from farmer to logistic and the timestamp should be 
 captured, changed owner list should be 'nil' at this point.

 b.When the goods are transferred from logistic to dairy, the owner should be changed from logistic to dairy and the timestamp should be 
 captured, the list of the changed owner should be available which should have the following data,
 changedowner from framer->>logistic along with the timestamp of goods transfer.

 c.When the goods are transferred from dairy to logistic, the owner should be changed from dairy to logistic and the timestamp should be 
 captured, the list of the changed owner should be available which should have the following data,
 changedowner from framer->>logistic->>dairy along with the timestamp of goods transfer.

d.When the goods are transferred from logistic to retailer, the owner should be changed from logistic to retailer and the timestamp should be 
 captured, the list of the changed owner should be available which should have the following data,
 changedowner from framer->>logistic->>dairy->>logistic along with the timestamp of goods transfer.

e.When the goods are transferred from retailer to customer, the owner should be changed from retailer to customer and the timestamp should be 
 captured, the list of the changed owner should be available which should have the following data,
 changedowner from framer->>logistic->>dairy->>logistic->>retailer along with the timestamp of goods transfer.



2. 



1.'To date' cannot be smaller than 'From date'
2.'To date' and 'From date' cannot be a future date
3.'To date' and 'From date' should be a date picker
4. Default 'To date' and 'From date' should be today's date
