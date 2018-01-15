```
Loan
------------------------------
+ id 	 : Integer
+ apr 	 : Float
+ years  : Float
+ amount : Float
+ sched_prepayments : [String, Float]
+ onetime_prepayments : [Date, Float]

------------------------------
+ calc_monthly_payment()
+ calc_payment_ppart()
+ calc_payment_ipart()
+ calc_principle_paid()
+ calc_principle_remaining()
+ calc_total_interest()
+ calc_interest_paid()
+ calc_interest_remaining()
+ calc_total_cost()
+ calc_total_remaining()
+ estimate_payoff_date()
+ calc_amortization_schedule()
------------------------------
Calculate vanilla loans
```

```
Mortgage( Loan )
------------------------------
+ monthly_insurance   : Float
+ monthly_maintenance : Float
+ pmi : Float
------------------------------
+ estimate_insurance()
+ estimate_maintenance()
+ estimate_pmi()
+ amortize_costs()
------------------------------
Calculate home loans
```





