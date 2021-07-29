The list of test cases:

# Test cases <a id="#testcases"></a> for [story](https://github.com/NutriSafe-DLT/producer-dashboard/issues/78)

1.In the menu under Auditing, 'Trace Transaction' button should be visible.

2.On clicking the 'Trace Transaction' button, the user should be navigated to the correct page.

3.The tile of the landing page, on clicking 'Trace Transaction' button should be 'NutriSafe Trace Transaction'

4.On the 'NutriSafe Trace Transaction' page there should be following fields available for search-Date and time range filter, Product ID text 
  box and Submit button.

5.Product ID should be marked mandatory (*)

6.'Date Time-end' cannot be smaller than 'Date Time-start'.

7.'Date Time-start' and 'Date Time-end' cannot be a future date.

8.'Date Time-start' and 'Date Time-end' should be a date picker.

9.Default 'Date Time-start' and 'Date Time-end' should be today's date and time should be current time.

10.If the Product ID field is not populated and Submit button is clicked then a message should be displayed on the screen suggesting the 
   Product ID is a mandatory field.

11.Verify the date and time displayed in the output should be in DD.MM.YYYY HH:MM format


12.On selecting an appropriate date and time range where the transaction reflects from Farm ->> Logistic and the quantity transferred is 100 
   for a particular ProductID and clicking 'Submit' button, the following data should be reflected-
  
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;

13.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy and the quantity transferred 
   is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected along with the timestamp-
  
  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
  24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;   


  24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;
  24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009'
                       Quantity--100;
   
   
14.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics and the 
   quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected along 
   with the timestamp-
  
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;    
   24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;


  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
  24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;

   
  24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;
  24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009'
                       Quantity--100;


15.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics->> Wholesaler 
   and the quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected 
   along with the timestamp-
    
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-100;


   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;    
   24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;


   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;

   
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009'
                       Quantity--100;


16.On selecting an appropriate date and time range where the transaction reflects from Farm->>Logistic->>Dairy->>Logistics->>       
   Wholesaler->>Retailer and the quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following 
   data should be reflected along with the timestamp-
  
    
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity--100;
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Retailer;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 13:55:55 Type of Action-changeOwner;
                       From-Logistics;
                       To-Wholesaler;
                       Quantity-100;
    

   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-100;


   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;    
   24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;


  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;
  24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--100;
  24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;

   
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009'
                       Quantity--100;

17.Verify the data displayed should be in descending order of the date and time.

18.Verify when the date and time of the 'inventory change'(receiver and  giver) is not the same in a particular transaction, it is highlighted in red.

19.Verify data displayed on the page should be within the date and time range selected used for search
   
