# Sequence Of Events
This will evolve as storyboarding takes shape.

__Terminology__

- Customer = Stakeholder
- Assessment = the 3-month term in which several Gophish campaigns are executed
- Engagement = a series of recurring Assessments (3-month terms), possibly without an end date


__Customer Signs Up__
1. Create Customer record (Mongo)
1. Customer selects templates from the pool of 500
1. Customer may design/submit their own custom templates.


__Customer Begins Engagement (Assessment?)__
1. Create 3 groups from target pool, randomly assigned
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Group naming convention?  `{cust_id}_{start_date}_{seq}`*
2. Get 3 templates, low, med, high
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Do we randomly pick from a pool of templates that the stakeholder has approved/created?*
3. Get landing page.

 _How is this determined?  By the customer?_
1. Create 3 Gophish (GP) campaigns
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Campaign Naming convention? `{cust_id}_{start_date}`*
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Each campaign gets one group, one template, one landing page.*
1. Schedule 3 campaign completion tasks for 3 months from now
1. Schedule report event for 1 month from now
1. Schedule quarterly report for 3 months from now
1. Schedule yearly report for 12 months from now


Fast forward to 1 month from engagement start….
1.	Scheduled task runs - monthly report is generated and emailed to customer POC
1.	Schedule report event for 1 month from now


Fast forward to 3 months from engagement start….
1. Scheduled task runs, completing the campaigns and submitting 3 new campaigns
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*In each new 3-month term – should the users be shuffled into 3 new groups, so that they get different templates than the people they were grouped with before?*



__Other Questions__

![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*When will the scheduled reports typically run?  On engagement monthaversary?*

![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Will the monthly report and the quarterly report both be run at months 3, 6 and 9?*

![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)...*Will the monthly and quarterly and annual reports be run at month 12?*


