# Midterm Practical Exam — Variant 12 (Allow-List Network ACLs and an Incident IP Block)

- **Student name:** SOEUN SEREYVATH
- **Student ID:** e20220907
- **Learner Lab user name:** voclabs/user5623393=SOEUN_SEREYVATH
- **Blocked public IP:** 117.20.117.55
- **Date completed:** 2026-12-04

## 1. Custom VPC

![fw-vpc subnets and route table](images/01-fw-vpc-subnets.png)

## 2. Allow-List NACLs

![fw-web-nacl rules](images/02-fw-web-nacl-rules.png)
![fw-app-nacl rules](images/03-fw-app-nacl-rules.png)

## 3. Acceptance Tests

![Internet 8080 blocked despite fw-app-sg](images/04-app-8080-blocked.png)
![Web to app and software updates](images/05-web-to-app-and-updates.png)
![Web tier through the browser](images/06-browser-web-tier.png)

## 4. Incident Block

![DENY rule for my /32](images/07-block-my-ip-rule.png)
![Browser blocked, CloudShell allowed](images/08-blocked-vs-cloudshell.png)

## 5. README Question

**Why no Security Group could do it (1–3 sentences):**

Security Groups support only ALLOW rules, so they cannot deny one specific address while still allowing everyone else from 0.0.0.0/0. A Network ACL supports explicit DENY rules that are evaluated in rule-number order, so my DENY rule 90 for 117.20.117.55/32 matches before the ALLOW rule 100 for 0.0.0.0/0 on port 80 and blocks only that one address.

## Clean-Up Confirmation

- [x] `fw-web`, `fw-app`, `fw-web-sg`, `fw-app-sg`, `fw-igw`, and `fw-vpc` (with both NACLs) deleted.
