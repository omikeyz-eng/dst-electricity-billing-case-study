When the Clock Changes but the Meter Doesn’t

A Daylight Saving Time Case Study in Electricity Billing

Abstract
This case study documents a real-world example of how daylight saving time (DST) can introduce subtle but systematic errors into time-based electricity billing. The issue arose not from meter faults or malicious intent, but from a mismatch between how smart meters record time and how retailers classify billing intervals. While the financial impact per customer was small, the issue became material when considered at scale.
Background

Like many solar and EV households, I wanted to reduce electricity costs by understanding when I was using energy, not just how much. To do this, I analysed half-hourly interval data using Microsoft Access and SQL, grouping consumption into tariff windows such as super off-peak, off-peak, shoulder, and peak.
This analysis relied on predictable loads — particularly overnight EV charging — to validate whether intervals were being classified correctly.

Initial Observation
Following the transition to daylight saving time, my calculated totals for super off-peak usage no longer aligned with expectations. The discrepancy was small — measured in cents — but consistent.

Specifically:
Meter data is recorded in 30-minute intervals
Midnight charging of a Nissan Leaf should consistently show ~3.3–3.34 kWh per interval
After DST began, one of these expected intervals appeared to be missing or shifted
This caused one 30-minute block to fall into the wrong tariff tier, followed by a second misclassified block
The total daily consumption was correct, but the timing classification was not.

Key Insight
To understand the discrepancy, I contacted AusNet (the distribution network operator) to ask how meters handle daylight saving time.

The response was critical:
Smart meters do not change their internal clock.
They always record time in AEST.
It is the retailer’s responsibility to translate timestamps for billing.
This meant the issue was not with the meter, but with how billing systems were interpreting interval timestamps during DST.
At this point it became clear that:
DST introduces a one-hour reference shift
If billing logic does not account for this correctly, energy is misclassified
Customers are unlikely to notice unless they analyse interval-level data

Escalation to Retailer
I reported the issue to my electricity retailer (OVO Energy), explaining that:
the discrepancy was systematic, not random
it affected tariff classification, not total consumption
the issue would apply to all customers with time-based tariffs
Initial engagement was limited, largely because the issue was difficult to explain without understanding interval data and time references. The discrepancy was described as “negligible” on a per-customer basis.
I made it clear that while the individual impact was small, the issue was systemic and would be escalated publicly if unresolved.

Scale Effect
While many customers would never notice this issue, households with:
EVs
overnight charging
large, predictable loads
or interval-level analysis
were more likely to detect it.
At the time, I estimated that if the same misclassification applied across the customer base, the cumulative impact could be in the tens of thousands of dollars. The issue was not about individual compensation, but about billing integrity.
A small goodwill payment was eventually offered, and the retailer acknowledged a calculation issue.

Resolution
In the following year, after the next DST transition, the issue no longer occurred. Interval classifications aligned correctly with tariff windows, indicating that billing logic had been updated.
The issue took months to resolve and was effectively overtaken by the end of the DST period, but the underlying problem was fixed.

Lessons Learned
Totals can be correct while classifications are wrong
Billing errors can hide inside time buckets even when overall consumption looks accurate.
Daylight saving is a reference-frame problem
If system clocks and billing logic do not align, errors are inevitable.
“Negligible per customer” does not mean negligible system-wide
Small errors scale quickly across large customer bases.
Most customers cannot see what they are not shown
Without interval analysis, these issues remain invisible.

Conclusion
There is no suggestion that this issue was intentional. It was a systems problem caused by an incorrect assumption about time handling during daylight saving transitions.
This case study is shared so others — customers, retailers, and regulators — are aware that time alignment matters. People do not know what they cannot see, until someone points it out.

Author
M.J.Moulton
Independent solar and EV customer, Victoria, Australia
(Published for educational purposes)
