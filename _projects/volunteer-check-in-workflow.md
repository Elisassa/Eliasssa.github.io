---
title: Volunteer Check-in Workflow
summary: A Power Automate and SharePoint workflow that manages volunteer check-in reminders, confirmation responses, escalations, and record updates.
stack: [Power Automate, SharePoint, Outlook]
project_type: Nonprofit automation
timeline: June 2026
---

## The problem

Supervisors manually tracked volunteer check-in dates, sent follow-ups,
and updated SharePoint records.

The process included several requirements, such as upcoming reminders,
overdue follow-ups, missing dates, escalations, and confirmation after a
scheduled check-in.

The goal was to bring these rules into one workflow while keeping it
simple for supervisors to use and for the organization to maintain.

## What I built

I built a scheduled Power Automate workflow that checks volunteer records
in SharePoint, sends the appropriate follow-up, and updates confirmed
check-ins automatically.

## Workflow architecture

![Volunteer check-in workflow architecture](/assets/images/Volunteer checkin architecture.png)

The flow runs on a schedule, reads the current records, evaluates the
check-in rules, and sends the appropriate email or update.

## Design decisions

### Why I used concurrency

The confirmation email waits for the supervisor to select **Yes** or
**No**.

By default, `Apply to each` processes records one by one. If one
supervisor did not respond, the records behind it would not continue.

I enabled concurrency inside the loop so one delayed response would not
block the remaining confirmation emails.

Trigger concurrency stays off so the daily flow can still run while an
earlier response is pending. A separate workflow could handle responses,
but for the current workload that would add more complexity than needed.


> 📚 **Recommended reading:**
> [ Power Automate Apply to Each Loops 20x Faster](https://www.matthewdevaney.com/power-automate-apply-to-each-loops-20x-faster/) by Matthew Devaney
>
> This article helped me understand Apply to each concurrency and the
> trade-offs of parallel processing.



### Managing long-running runs

The confirmation action waits for the supervisor to select **Yes** or
**No**, so a flow run may remain active until a response is received.

I set a timeout for the action and used **Configure run after** to handle
each outcome:

- **Yes:** update the SharePoint record in a single action
- **No:** leave the check-in unconfirmed
- **Timeout or failure:** notify the workflow owner for follow-up

The notification identifies the related record, making it easier to
follow up when no response is received.

It also helps show where additional guidance or follow-up may be needed
as users adopt the new process.

### Supporting adoption and handover

Supervisors only need to keep the check-in dates current and respond to
the confirmation email.

I created a user guide explaining these steps and handover notes covering
the workflow logic, monitoring, and common issues.

This makes the process easier to use and allows someone else to maintain
it in the future.



## Takeaway

Because the process depends on someone responding, I had to think
carefully about delays, timeouts, and what should happen when no response
comes back.

This project reminded me that a good workflow does not need to be
complicated. It needs to work reliably, fit the organization using it,
and be easy for someone else to maintain.
