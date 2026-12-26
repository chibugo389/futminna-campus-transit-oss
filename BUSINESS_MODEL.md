#CONTEXT
An open source shuttle tracking API and mobile application for Nigeria university, Federal University of Technology, Minna (FUTMINNA).

##Users
 -unviersity mangement
 -campus transport operators 
 -students

## Challenges
-Tight university budgets
-Unreliable power 
-Internet
-Limited technical staffs
Challenges include tight budgets, slow procurement, unreliable power and
internet, and limited in-house technical staff.

## Evaluating monitezation strategies

### Strategy 1: Open-Core model
Free: 
-Live shuttle location tracking
-Estimated arrival times
-Viewing routes and bus stops
-A mobile app for students, staff and drivers
-A public API 

Paid:
-single sign-on: users can sign-in with an app account they already have.
-audit logs:record of what was done,who did it and when.
 -analytics: apps data report
 -high availability: the system is set up to keep running even when something fails.


Pros: free entry encourages adoption; universities can self-host.
Cons: needs skilled staff to run; users may resent useful features being paid;
free users may never upgrade.


## Strategy 2: Managed SaaS
The software stays open-source. We charge each university a session or yearly
fee for hosting, updates, support and training.

Pros: easy for universities without IT capacity; predictable income; all
features stay open.
Cons: hosting costs; we are responsible for downtime; others can host the same code and compete.

## Comparison
| Factor | Open-Core | Managed SaaS |
|---|---|---|
| Setup effort for university | High | Low |
| Our running cost | Low | High |
| Income predictability | Low | Medium to high |
| Community trust | Medium | High |

## IP Protection
- License under AGPLv3, so anyone who modifies the software and offers it over a network must share their source code with its users.
- Protect the project name and logo through trademark registration.
- Require a contributor license agreement if we later offer commercial licenses.

## Community Trust
-Keep core tracking free and open.
-Publish a roadmap and make decisions openly.
-Comply with the Nigeria Data Protection Act 2023 and collect only necessary location data.
