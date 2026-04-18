How many flight per user watching  
how many cities from and to  
How many user  
How many new discount per minutes  
Should we aggregate discount like connect cities for  

## topic creation strategy

- topic name _from-to_ city name or city code to avoid conflict.
    - how many possible topics. say there are 10,000 cities have airport. assume 10% of them has discount flight between then it's (10000 * 1%) x (10000 * 1%) = 10,000 topics
    - 100 message per topic per day average 200 characters per message assume. total is 100 x 200 x 10,000 = 200, 000, 000 characters per day 200 gb publish per day. total is 1,000,000 message per day so one cluster should be enough.
    - [paypay process 1.3 trillion message per day with 20,000 topics and 1,500 broker and 85 clustert]([https://medium.com/paypal-tech/scaling-kafka-to-support-paypals-data-growth-a0b4da420fab#:~:text=During the 2022 Retail Friday,to handle the traffic surge.)](https://medium.com/paypal-tech/scaling-kafka-to-support-paypals-data-growth-a0b4da420fab#:~:text=During%20the%202022%20Retail%20Friday,to%20handle%20the%20traffic%20surge.)) which so one cluster could handle suggest  
        from - to city (how may topics, how many message per topic in 85 cluster.)  
        message per notification (200 characters (ut))