# Week 20: 20th–29th November 2026

## What I covered this week
- Domain 3.3: review (20th), cold re-audit (23rd, 15 questions incl. 3 carry-overs)
- Domain 3.4 (resilience and recovery): self-audit and lessons (24th), review (25th), Messer videos (26th, 28th)

## Objective progress
- 3.3 closed: 10 solid, 4 shaky, 1 blank. Misses were wording precision; EAP blank for the second time.
- 3.4: audit, lessons and Messer done; cold re-audit pending (counts after it; displaced from the 30th by month-end recovery days, now to be scheduled around school clearance on 2nd–3rd December)
- Checkpoint: 2/12 closed. The 3.2 and 3.3 re-audits landed 9 days apart (14th and 23rd Nov); 3.4's is pending. The pace needed for 15th January is about 5 days per objective, so 15th January will be missed. New checkpoint date to be set after the 3.4 re-audit.
  
## Most significant concept I learned
Clustering vs load balancing. Cluster servers know about each other's existence and have shared storage that keeps them in sync with one another, acting as a single system. Load balancing servers don't know about each other's existence, the load balancer lives in front of the servers and distributes traffic across them so one doesn't get overloaded (also detects a failed server through health checks and stops sending it traffic, routing to the rest).

## Most useful confusion I resolved
Parallel processing had two definitions: Messer's (spread work across multiple processors for resiliency), and another AI model's (run the recovery environment alongside production). RESOLVED IT: both appear in study material. As a recovery test it means running the backup alongside production and comparing results without cutting over; failover is the test that actually switches production to backup environment. Scenario wording decides.

## Most significant realization
The 10-day cap closed on the 29th, a Sunday and a planned recovery day, and I never put the compile in a working slot, so the log slipped to 1st December, two days over. Only two days in the window were excused, so the cap was fine; the slot was missing. New rule: when the cap day is an excused day, close the log on the last working day before it, in a 30-minute slot before 7pm.

## Honest reflection on the week
Active 4 (23, 24, 26, 28), review 2 (20, 25), gap 2 (21, 27), excused Sunday 1 (22), planned recovery 1 (29, also a Sunday). Week 19 was 7 active and 0 gap. Not done: practice sim (second week), logic bomb recall. THM rooms and the SSL stripping note were dropped per the pace rule. The log closed on 1st December, two days past the cap.

## External factors affecting execution
Planned data-analysis session fell through (20th–21st), insufficient sleep (25th–26th), Malltiply enquiries and a supplier trip (26th–27th).

## Next week focus
- 3.4 cold re-audit on the first working day after school clearance (2nd–4th December), with EAP and logic bomb recall; set the new checkpoint date after it
- Domain 4.1: cold audit, lessons and Messer (re-audit lands in week 22)
- 15-question practice block on the re-audit day
- Weekly log capped at 10 days (closes 9th December; compile it on the 8th in a working slot before 7pm)
- Sunday exempted from execution
