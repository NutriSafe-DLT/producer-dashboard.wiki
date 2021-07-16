The list of test cases:

# Test cases <a id="#testcases"></a>

1.In the menu under Auditing, 'Trace Transaction' button should be visible.

2.On clicking the 'Trace Transaction' button, the user should be navigated to the correct page.

3.The tile of the landing page, on clicking 'Trace Transaction' button should be 'NutriSafe Trace Transaction'

4.On the 'NutriSafe Trace Transaction' page there should be following fields available for search-Date and time range filter, Product ID text box and Submit button.

5.Product ID should be marked mandatory (*)

6.'To date' cannot be smaller than 'From date'.

7.'To date' and 'From date' cannot be a future date.

8.'To date' and 'From date' should be a date picker.

9.Default 'To date' and 'From date' should be today's date and time should be current time

10.If the Product ID field is not populated and Submit button is clicked then a message should be displayed on the screen suggesting the 
   Product ID is a mandatory field.

11.On selecting an appropriate date and time and entering an available ProductID for which there has been goods transfer for the given time 
   range and clicking 'Submit' button, the following data should be reflected-
  
   Type of Action-changeOwner
   From-Name_of_an_Actor_from_whom_the_order_is_sent
   To-Name_of_an_Actor_to_whom_the_order_is_sent
   Quantity-The_Quanity_of_the_order
    
   Type of Action-inventory changed
   From-Name_of_an_Actor_from_whom_the_order_is_sent
   To-Name_of_an_Actor_to_whom_the_order_is_sent
   Quantity-Total_Quantity_including_the_new_order


12.Selecting date and time range where the latest transaction is from dairy to logistic and the quantity transferred is 100, the data should be reflected in the following manner-

   Type of Action-changeOwner
   From-Name_of_an_Actor_from_whom_the_order_is_sent_would be nill
   To-Name_of_an_Actor_to_whom_the_order_is_sent_would be nill
   Quantity-The_Quanity_of_the_order_would_be_nill
    
   Type of Action-inventory changed
   From- Dairy
   To-Logistic
   Quantity-total_inventory+100

13.Selecting date and time range where the latest transaction is from farm to logistic and the quantity transferred is 100, the data should be reflected in the following manner-

   Type of Action-changeOwner
   From-Name_of_an_Actor_from_whom_the_order_is_sent_would be nill
   To-Name_of_an_Actor_to_whom_the_order_is_sent_would be nill
   Quantity-The_Quanity_of_the_order_would_be_nill
    
   Type of Action-inventory changed
   From- farm
   To-Logistic
   Quantity-total_inventory+100



12.For a specific product ID the list of changedowner should be available along with the timestamp when the physical custody of the goods is changed from one owner to other.

13.When the goods are transferred from farm to logistic, the owner should be changed from farmer to logistics and the timestamp should be 
 captured, changedowner list should be 'nil' at this point.

14.When the goods are transferred from logistics to dairy, the owner should be changed from logistics to dairy and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics along with the timestamp of goods transfer.

15.When the goods are transferred from dairy to logistics, the owner should be changed from dairy to logistics and the timestamp should be 
 captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy along with the timestamp of goods transfer.

16.When the goods are transferred from logistics to wholesaler, the owner should be changed from logistics to wholesaler and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic along with the timestamp of goods transfer.

17.When the goods are transferred from wholesaler to logistics, the owner should be changed from wholesaler to logistics and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic->>wholesaler along with the timestamp of goods transfer.

18.When the goods are transferred from logistics to retailer, the owner should be changed from logistics to retailer and the timestamp should be captured, the list of the changedowner should be available which should have the following data,
 changedowner from framer->>logistics->>dairy->>logistic->>wholesaler->>logistics along with the timestamp of goods transfer.




