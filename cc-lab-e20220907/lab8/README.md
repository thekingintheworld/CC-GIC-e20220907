# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** SOEUN SEREYVATH
- **Student ID:** e20220907
- **Date completed:** 2026-12-26
- **Public estimate link:** https://calculator.aws/#/estimate?id=058e0fd3ee1e55dbaec5d3b1aa9df902680393a5
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 244.92 | 2,939.04 |
| **Total** | **328.58** | **3,942.96** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

   **Amazon RDS for MySQL** costs the most: 244.92 USD per month, about 75% of the 328.58 USD total. The main reason is the **Multi-AZ** deployment. AWS runs two `db.m6g.large` instances, a primary and a standby in another Availability Zone, so I pay for two database instances and two copies of the 100 GB gp2 storage. The database also runs 24 hours a day (100% utilization), while the EC2 workload scales down outside peak time.

2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

   With **Single-AZ** the RDS cost goes down from 244.92 USD to **122.46 USD per month**, exactly half, which saves 122.46 USD per month or about 1,469.52 USD per year. The calculator showed 144.36 USD for Single-AZ while RDS Proxy was still turned on; without the proxy (21.90 USD per month) it is 122.46 USD. With Single-AZ I lose the **standby copy** in a second Availability Zone and the **automatic failover**. If that Availability Zone or the instance fails, or during some maintenance, the database stops until it is repaired or restored from a backup, so the application goes down and recent data can be lost.

3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

   With On-Demand pricing I pay only for the hours each instance runs. The second instance runs only during the peak, 8 hours 30 minutes on weekdays (about 185 hours per month). The first instance runs all month (730 hours), so the total is about **915 instance-hours** instead of **1,460** for 2 instances all the time. That is about 37% fewer hours: around 15.37 USD instead of 24.53 USD for the t4g.small instances at 0.0168 USD per hour. At night and on weekends one instance is enough, so paying for a second one would waste money.

4. Why is it useful to estimate the cost of an architecture **before** deploying it?

   - **No surprise bills.** I know the monthly cost (328.58 USD) before anything runs, so I can check that it fits the budget.
   - **Compare options cheaply.** I can test choices without creating resources. Multi-AZ versus Single-AZ doubled the database cost, and for EC2 a Savings Plan showed 5.33–6.13 USD per month against 11.86 USD for On-Demand for one t4g.small.
   - **Find the expensive part.** The estimate shows that RDS is 75% of the cost, so that is where to optimize first, for example by choosing a smaller instance or a Reserved Instance.
   - **Plan and share.** The CSV export and the public link let me show the cost to a team or a client and get it approved before deploying.
