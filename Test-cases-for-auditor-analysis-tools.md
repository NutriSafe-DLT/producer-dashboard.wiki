The list of test cases:

# Test cases <a id="#testcases"></a>

1.In the menu under Auditing, 'Trace Transaction' button should be visible.

2.On clicking the 'Trace Transaction' button, the user should be navigated to the correct page.

3.The tile of the landing page, on clicking 'Trace Transaction' button should be 'NutriSafe Trace Transaction'

4.On the 'NutriSafe Trace Transaction' page there should be following fields available for search-Date and time range filter, Product ID text 
  box and Submit button.

5.Product ID should be marked mandatory (*)

6.'To date' cannot be smaller than 'From date'.

7.'To date' and 'From date' cannot be a future date.

8.'To date' and 'From date' should be a date picker.

9.Default 'To date' and 'From date' should be today's date and time should be current time

10.If the Product ID field is not populated and Submit button is clicked then a message should be displayed on the screen suggesting the 
   Product ID is a mandatory field.

11.On selecting an appropriate date and time range where the transaction reflects from Farm ->> Logistic and the quantity transferred is 100 
   for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected-
  
   00.00.0000 00:00:00 Type of Action-changeOwner;
                       From-nil;
                       To-nil;
                       Quantity-nil;
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;

12.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy and the quantity transferred 
   is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected along with the timestamp-
  
   00.00.0000 00.00:00 Type of Action-changeOwner;
                       From-nil;
                       To-nil;
                       Quantity-nil;
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

13.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics and the 
   quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected along 
   with the timestamp-
  
   00.00.0000 00:00:00 Type of Action-changeOwner;
                       From-nil;
                       To-nil;
                       Quantity-nil;
    
   24.11.2020 11.11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;
    
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;


14.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics->> Wholesaler 
   and the quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be reflected 
   along with the timestamp-
  
   00.00.0000 00:00:00 Type of Action-changeOwner;
                       From-nil;
                       To-nil;
                       Quantity-nil;
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;
    
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity-+100;

15.On selecting an appropriate date and time range where the transaction reflects from Farm->>Logistic->>Dairy->>Logistics->>Wholesaler- 
   >>Retailer and the quantity transferred is 100 for a particular ProductID  range and clicking 'Submit' button, the following data should be 
   reflected along with the timestamp-
  
   00.00.0000 00:00:00 Type of Action-changeOwner;
                       From-nil;
                       To-nil;
                       Quantity-nil;
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11.52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;
    
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 13:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 13:55:55 Type of Action-changeOwner;
                       From-Logistics;
                       To-Wholesaler;
                       Quantity-100;
    
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+100;

16.Verify the date and time displayed in the output should be in DD.MM.YYYY HH:MM format

17.Verify when the alert is set on an event, all the predecessors and successor transactions should be flagged in yellow triangle.

18.Verify the transaction where the alert is set is marked with an arrow.

19.Verify when the alert is set on a transaction, all predecessors and successor transactions of the should be displayed with the type action changedowner and inventory change with timestamp irrespective of the date and time selection in the following manner-

 00.00.0000 00:00:00 Type of Action-changeOwner;
                     From-nil;
                     To-nil;
                     Quantity-nil;
    
   24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11:11:25 Type of Action-changeOwner;
                       From-Farm;
                       To-Logistics;
                       Quantity-100;
    
   24.11.2020 11:52:34 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 11.52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-100;
    
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 13:55:45 From-Dairy;
                      To-Logistics;
                      Quantity-100;
    
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity-+100;

   24.11.2020 13:55:55 Type of Action-changeOwner;
                       From-Logistics;
                       To-Wholesaler;
                       Quantity-100;
    
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+100;
