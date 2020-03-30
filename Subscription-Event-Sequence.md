# Sequence Of Events
This will evolve as storyboarding takes shape.

## Terminology

- Customer = Stakeholder
- Subscription = a series of recurring Cycles (3-month terms), possibly without an end date
- Cycle = the 3-month term in which 3 simultaneous Gophish Campaigns are executed
- Campaign = we will use the Gophish definition
- Target = recipient email address

## Customer Signs Up
All of this data will be stored in the Mongo DB.
 * Create Customer record. 
 * Customer selects templates from the pool of 500.
 * Customer may design/submit their own custom templates.
 * Customer submits the list of targets.


## Customer Begins Subscription (and the first Cycle)
1. Randomly pull a set of templates, evenly distributed among levels LOW, MED, HIGH.
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *Do we randomly pick from a pool of templates that the stakeholder has approved/created?*
2. Randomly divide the targets into groups.  The number of groups will equal the number of templates that are being used during this Cycle.  The targets are randomly assigned to each group.
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *Group naming convention?*  `{cust_id}_{assessment_start_date}_{seq}`
3. Get landing page.
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *How is this determined?  Does the customer pick this, and can they pick multiples?*
4. Create 3 Gophish (GP) campaigns, each with a duration of 3 months.
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *Campaign Naming convention?* `{cust_id}_{assessment_start_date}`
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *Each campaign gets one group, one template, one landing page.*
5. Schedule an Assessment completion task for 3 months from now.  It will complete the 3 Gophish campaigns and start a new Assessment.
6. Schedule 2 report events for 1 and 2 months from now.
7. Schedule quarterly report for 3 months from now.
8. Schedule yearly report for 12 months from now.



## Fast forward to 1 month from engagement start…
 * Scheduled task runs - monthly report is generated and emailed to customer POC	


## Fast forward to 3 months from engagement start….
 * Scheduled task runs, completing the campaigns in the Assessment and starting a new Assessment with 3 new campaigns.
 * ![question](https://github.com/cisagov/cpa/blob/develop/img/Q-400.png)... *Before starting the next Assessment – should the targets be randomly shuffled into 3 new groups, so that they get different templates than the people they were grouped with before?*


## Customer Adds or Removes Target Emails During Assessment
CPA will update the current group(s) in Gophish on the fly.  Looks like `gophish.api.groups.put(group)` would support that.

## Other Questions?






