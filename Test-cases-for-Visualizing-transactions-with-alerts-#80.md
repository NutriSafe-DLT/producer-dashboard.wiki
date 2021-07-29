The list of test cases:

# Test cases <a id="#testcases"></a> for [story](https://github.com/NutriSafe-DLT/producer-dashboard/issues/80)

1.In the menu under Auditing, 'Trace alerts' button should be visible.

2.On clicking the 'Trace alerts' button, the user should be navigated to the correct page.

3.The tile of the landing page, on clicking 'Trace alert' button should be 'NutriSafe Trace Alerts'

4.On the 'NutriSafe Trace Transaction' page there should be following fields available for search-Date and time range filter, Product ID which is a text box and a drop down and Submit button.

5.Product ID should be marked mandatory (*)

6.'Date Time-end' cannot be smaller than 'Date Time-start'.

7.'Date Time-start' and 'Date Time-end' cannot be a future date.

8.'Date Time-start' and 'Date Time-end' should be a date picker.

9.Default 'Date Time-start' and 'Date Time-end' should be today's date and time should be current time.

10.If the Product ID field is not populated then the Submit should be disabled.

11.Verify on populating a valid or existing Product ID in the Product Id field, Submit button is enabled.

12.Verify if the Product ID is invalid or doesn't exist then the Submit button should stay disabled.


11.Verify the date and time displayed in the output is in DD.MM.YYYY HH:MM:SS format

12.Verify when the date and time of the 'inventory change' in a particular transaction is not the same, it is highlighted.

13.Verify the data displayed should be in descending order of the date and time.

14.Verify when an alert is set on any of the transactions of a Product ID then all transactions should be marked with a yellow "!" triangle.

15.Verify the starting transaction activateAlarm should be additionally marked with an arrow next to it.

16.Verify only the transactions of a Product ID is displayed which has atleast one activateAlarm in one of the transaction.

17.Verify when the date and time of the 'inventory change'(receiver and  giver) is not the same in a particular transaction, it is highlighted.

18.Verify the data displayed should be in descending order of the date and time (the newest transaction should be on the top).

19.Verify when the date and time is selected in such a manner that the alert falls out of this range then only the transactions which fall in the range are displayed.

20.Verify when the date and time of the transaction is selected in such a manner that the alert falls in this range then all the transactions (predecessor and successor)also should be displayed irrespective of the selected date the range.

21.Verify when the alert is set at farm and the product has reached logistics (farm->>logistic) and the alert falls under the selected date and time range the following data should be displayed-

 24.11.2020 11:56:34 Type of Action-alert set
                      Company-Farm;
                      Product-Milk009;  
                

 24.11.2020 11:56:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;


22.Verify when the alert is set at logistics(farm->>logistic) and the product has reached dairy (farm->>logistic-->dairy) and the alert falls under the selected date and time range the following data should be displayed-

  24.11.2020 11:56:34 Type of Action-alert set
                      Company-Logistics;
                      Product-Milk009;  
                
 24.11.2020 11:56:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics;
                      PreID-Shipment002
                      amountDif-100

 24.11.2020 11:56:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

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
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;

23.Verify when the alert is set at Dairy(farm->>logistic->>dairy) and the product has reached logistics2 (farm->>logistic-->dairy->>logistics2) and the alert falls under the selected date and time range the following data should be displayed-

 24.11.2020 12:58:34 Type of Action-alert set
                      Company-Dairy;
                      Product-Milk009;  
24.11.2020 12:58:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Dairy;
                      PreID-Shipment003
                      amountDif-75
 24.11.2020 12:58:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics;
                      PreID-Shipment002
                      amountDif-100
 24.11.2020 12:56:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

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

  24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity--75;    
  24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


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
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
 24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;

24.Verify when the alert is set at Dairy(farm->>logistic->>dairy->>Logistics2) and the product has reached wholesaler(farm->>logistic-->dairy->>logistics2->>wholesaler) and the alert falls under the selected date and time range the following data should be displayed-

 24.11.2020 14:59:34 Type of Action-alert set
                      Company-Logistics2;
                      Product-Milk009; 
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Dairy;
                      PreID-Shipment003
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics;
                      PreID-Shipment002
                      amountDif-100
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--75;
   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+75;
 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity--75;    
 24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-75;

  24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity--75;    
  24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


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
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
 24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;

25.Verify when the alert is set at wholesaler(farm->>logistic->>dairy->>Logistics2->>wholasaler) and the product has reached retailer(farm->>logistic-->dairy->>logistics2->>wholesaler->>retailer) and the alert falls under the selected date and time range the following data should be displayed-

 24.11.2020 14:59:34 Type of Action-alert set
                      Company-Logistics2;
                      Product-Milk009; 
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Wholesaler;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Dairy;
                      PreID-Shipment003
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics;
                      PreID-Shipment002
                      amountDif-100
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

  24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity--75;
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Retailer;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 13:55:55 Type of Action-changeOwner;
                       From-Logistics;
                       To-Wholesaler;
                       Quantity-75;
    


24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--75;
   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+75;
 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity--75;    
 24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-75;

  24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity--75;    
  24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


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
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
 24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;


26.Verify when the alert is set at retailer(farm->>logistic->>dairy->>Logistics2->>wholesaler->>retailer) and the product has reached retailer(farm->>logistic-->dairy->>logistics2->>wholesaler->>retailer->>customer) and the alert falls under the selected date and time range the following data should be displayed-

 24.11.2020 14:59:34 Type of Action-alert set
                      Company-Retailer;
                      Product-Milk009; 

24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Retailer;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75

 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Wholesaler;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics2;
                      PreID-Shipment004
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Dairy;
                      PreID-Shipment003
                      amountDif-75
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Logistics;
                      PreID-Shipment002
                      amountDif-100
 24.11.2020 14:59:34  Type of Action-addPredecessor
                      Product-Milk009;
                      Company-Farm;
                      PreID-Shipment001
                      amountDif-100

  24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity--75;
   24.11.2020 14:05:58 Type of Action-inventory changed;
                       Owner-Retailer;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 13:55:55 Type of Action-changeOwner;
                       From-Logistics;
                       To-Wholesaler;
                       Quantity-75;
    


24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Wholesaler;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 13:55:55 Type of Action-inventory changed;
                       Owner-Logistics;
                       Product-Milk009;
                       Quantity--75;
   24.11.2020 12:55:45 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity-+75;
 24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity--75;    
 24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Logistics;
                       To-Dairy;
                       Quantity-75;

  24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Logistics2;
                       Product-Milk009;
                       Quantity-+75;
   24.11.2020 12:55:45 Type of Action-inventory changed;
                       Owner-Dairy;
                       Product-Milk009;
                       Quantity--75;    
  24.11.2020 11:52:34 Type of Action-changeOwner;
                       From-Dairy;
                       To-Logistics;
                       Quantity-75;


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
                       Owner-Logistic;
                       Product-Milk009'
                       Quantity-+100;
 24.11.2020 11:11:25 Type of Action-inventory changed;
                       Owner-Farm;
                       Product-Milk009'
                       Quantity--100;


19.On selecting an appropriate date and time range where the transaction reflects from Farm ->> Logistic and the quantity transferred is 100 for a particular ProductID and clicking 'Submit' button, the following data should be reflected-

24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Logistic; Product-Milk009' Quantity-+100; 24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Farm; Product-Milk009' Quantity--100;

20.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy and the quantity transferred is 100 for a particular ProductID range and clicking 'Submit' button, the following data should be reflected along with the timestamp-

24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 11:11:25 Type of Action-changeOwner; From-Farm; To-Logistics; Quantity-100;

24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Farm; Product-Milk009; Quantity-+100; 24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Logistics; Product-Milk009' Quantity--100;

21.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics and the quantity transferred is 100 for a particular ProductID range and clicking 'Submit' button, the following data should be reflected along with the timestamp-

24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100;
24.11.2020 11:52:34 Type of Action-changeOwner; From-Logistics; To-Dairy; Quantity-100;

24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 11:11:25 Type of Action-changeOwner; From-Farm; To-Logistics; Quantity-100;

24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Farm; Product-Milk009; Quantity-+100; 24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Logistics; Product-Milk009' Quantity--100;

22.On selecting an appropriate date and time range where the transaction reflects form Farm ->> Logistic->> Dairy->> Logistics->> Wholesaler and the quantity transferred is 100 for a particular ProductID range and clicking 'Submit' button, the following data should be reflected along with the timestamp-

24.11.2020 13:55:55 Type of Action-inventory changed; Owner-Wholesaler; Product-Milk009; Quantity-+100; 24.11.2020 13:55:55 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 12:55:45 Type of Action-changeOwner; From-Dairy; To-Logistics; Quantity-100;

24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100;
24.11.2020 11:52:34 Type of Action-changeOwner; From-Logistics; To-Dairy; Quantity-100;

24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 11:11:25 Type of Action-changeOwner; From-Farm; To-Logistics; Quantity-100;

24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Farm; Product-Milk009; Quantity-+100; 24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Logistics; Product-Milk009' Quantity--100;

23.On selecting an appropriate date and time range where the transaction reflects from Farm->>Logistic->>Dairy->>Logistics->>
Wholesaler->>Retailer and the quantity transferred is 100 for a particular ProductID range and clicking 'Submit' button, the following data should be reflected along with the timestamp-

24.11.2020 14:05:58 Type of Action-inventory changed; Owner-Wholesaler; Product-Milk009; Quantity-+100; 24.11.2020 14:05:58 Type of Action-inventory changed; Owner-Retailer; Product-Milk009; Quantity-+100; 24.11.2020 13:55:55 Type of Action-changeOwner; From-Logistics; To-Wholesaler; Quantity-100;

24.11.2020 13:55:55 Type of Action-inventory changed; Owner-Wholesaler; Product-Milk009; Quantity-+100; 24.11.2020 13:55:55 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 12:55:45 Type of Action-changeOwner; From-Dairy; To-Logistics; Quantity-100;

24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 12:55:45 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100;
24.11.2020 11:52:34 Type of Action-changeOwner; From-Logistics; To-Dairy; Quantity-100;

24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Dairy; Product-Milk009; Quantity-+100; 24.11.2020 11:52:34 Type of Action-inventory changed; Owner-Logistics; Product-Milk009; Quantity--100; 24.11.2020 11:11:25 Type of Action-changeOwner; From-Farm; To-Logistics; Quantity-100;

24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Farm; Product-Milk009; Quantity-+100; 24.11.2020 11:11:25 Type of Action-inventory changed; Owner-Logistics; Product-Milk009' Quantity--100;




 