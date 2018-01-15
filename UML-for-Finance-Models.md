```
Loan
+ id              = Column(Integer, primary_key=True)
apr             = Column(Float)
years           = Column(Float)
amount          = Column(Float)
date_created    = Column(DateTime, nullable=False)
date_modified   = Column(DateTime, nullable=False)
created_by  = Column(Integer, ForeignKey('User.id'), nullable=False)
modified_by = Column(Integer, ForeignKey('User.id'), nullable=False)

    def calc_monthly_payment(apr, years, amount):
        return round(payment, 2)
    def calc_payment_ppart():
    def calc_payment_ipart():
    def calc_principle_paid():
    def calc_principle_remaining():
    def calc_total_interest(apr, years, amount):
        return round(total_interest, 2)
    def calc_interest_paid():
    def calc_interest_remaining():
    def calc_total_cost(apr, years, amount):
        return round(total_cost, 2)
    def calc_total_remaining(apr, years, amount, current_period):
        return round(total_remaining, 2)
    def estimate_payoff_date():
    def calc_amortization_schedule():