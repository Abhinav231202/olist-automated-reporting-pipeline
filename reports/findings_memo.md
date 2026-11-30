# Memo: what the order data says about delivery, satisfaction and loyalty

**To:** Operations Manager · **From:** Data Analyst · **Data:** 85,549 valid orders, Oct 2016 – Jun 2018 (19 months loaded)
**Source:** the automated monthly operations report (`ops_report`, built 26 Nov 2026). All 39 data checks passed with 0 critical problems.

*Scenario note: Olist's real public data; the monthly report process is a scenario I designed.*

---

## The short version
Late deliveries are our most expensive operational problem: a late order gets about **2 stars less** in its review. Lateness
is concentrated in **Rio de Janeiro and the Northeast**, and it spikes when volume spikes. Fixing delivery is also the most
direct lever on the second problem: **97% of customers never order again**.

---

## Insight 1: a late delivery costs about 2 review stars
- **7.1%** of delivered orders arrived late (5,903 of 83,427), judged by calendar day against the date promised to the customer.
- Late orders score **2.21 out of 5** on average; on-time orders score **4.28**. That's **2.07 stars lower**.
- **64%** of late orders get a 1- or 2-star review, against **under 10%** of on-time orders.
- In other words, a late delivery turns a typically happy customer into an unhappy one.

## Insight 2: lateness is concentrated in a few places
- **Rio de Janeiro (RJ)** has the most late orders of any state: **1,427**, about a quarter of all late orders. That's as many as São Paulo,
  from a third of the deliveries (RJ is late 13.2% of the time; SP 4.2%).
- The **Northeast** has the highest rates: Alagoas (AL) **22.6%** late, Maranhão (MA) **18.0%**, Sergipe (SE) **17.3%**, Ceará (CE) **15.3%**.
  Nine Northeastern states make up 9.5% of deliveries but **18.5%** of late orders.
- **16 of 27 states** are worse than the national 7.1%. Small states should be read with care (AL is 358 deliveries; RR only 36).

## Insight 3: delivery breaks down when volume peaks, and customers rarely come back
- **Black Friday 2017:** 1,176 orders on 24 November alone, more than double any other day. November revenue reached the best month
  on record, **R$ 1,003,862 (+52.1%)**, but the late rate tripled from **4.2% in October to 12.4%**, and the average review fell from 4.21 to 3.99.
- The worst months for lateness were actually **February and March 2018 (14.1% and 19.0% late)**, when volume stayed near peak levels.
  Since April 2018 it has recovered; June 2018 was the best month so far at **1.1%** late.
- Only **3.0%** of customers (2,502 of 82,763) ordered more than once, and only **2.1%** ordered on two or more different days.
  Most revenue therefore depends on winning new customers every month.

---

## Recommendation
**Set a delivery-performance target for Rio de Janeiro and the Northeast, and plan carrier capacity before peaks.**
1. Review carriers and promised delivery dates for RJ first: it has the most late orders, so it gives the biggest gain per change.
   For the Northeast, consider setting more realistic promised dates, since a promise kept scores better than a fast promise broken.
2. Agree extra carrier capacity before Black Friday and other known peaks, using the 2017 volumes (Nov orders +63% vs Oct) as the planning number.
3. Track it monthly in the automated report: the late rate by state and the review gap are already on the Summary and Charts sheets.

**What it could be worth:** bringing RJ to São Paulo's rate (4.2%) would have avoided about **980 late orders** in this period, about
**1 in 6** of all late orders. That's roughly 980 customers who would likely have left a good review instead of a bad one.

*Limits: reviews show correlation, not proof that lateness alone caused the low score. "Late" uses calendar days against the date promised.
Revenue = product price excluding shipping.*
