## Criteria

We want design that meets following criteria

- Support features
  - make a payment (P)
  - refund (R)
  - check payment status (C)
- Uniform way to use multiple different payment processing vendors (Stripe, Paypal etc).
- Isolated a payment processing vendor implementation details from the other.
- Easy to add or remove a processing vendor

## Design

- `PaymentRequest` represents a payment request. 
- `Transaction` It represents the details of a transaction. 

```
       |-----------------|    |-----------------|                                                         
       | PaymentRequest1 |    | PaymentRequest2 |                                                     
       |-----------------|    |-----------------|                                                         
                  \                  /                                     
                   \                /                                      
                    \              /                                       
                     v            v                                        
                |-----------------------|                                                    
                |  PaymentServiceFinder |                                                  
                |-----------------------|                                                    
                     /           \                                     
                    /             \                                    
                   /               \                                    
          |----------------|  |-----------------|                                                          
          |  PaypalService |  | StripeService   |                                                       
          |----------------|  |-----------------|
 
```

- `PaymentServiceFinder` is responsible for finding right `PaymentService` given a `PaymentRequest`