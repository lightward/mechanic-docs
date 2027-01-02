# Data

## Residency

Mechanic stores all data in the US, on encrypted volumes provided by Crunchy Data and AWS. Data encryption keys are managed by Crunchy Data.

For more details, see Crunchy Data's [Security](https://www.crunchydata.com/security) documentation.

## Retention of events

An event is retained for a default of 15 days after the event is considered "complete" (see definition below). This interval cannot be changed for a Mechanic account. Expunged data may persist in encrypted database backups for a limited period of time.

{% hint style="info" %}
If you want to have your data retained for longer, start here:

[Can I have my Mechanic data retained for more (or less) than 15 days?](../../faq/can-i-have-my-mechanic-data-retained-for-more-or-less-than-15-days.md)
{% endhint %}

For Mechanic accounts that have been inactive for more than 15 days, events are deleted 15 days _after the event's latest activity_, whether or not an event is "complete". See [Inactive accounts](#inactive-accounts).

Retained event information includes:

* Event data (for Shopify events, this means the payload of the related webhook)
* Task runs for those events (i.e. the result of rendering task Liquid with the related event data)
* Action runs for those events, and their results

For the purposes of data retention, an event is considered "complete" when all of the following are true:

1. The event has no related runs which are pending (i.e. event/task/action runs that have neither succeeded nor failed). A run that was cancelled counts as failed.
2. The event's descendent events, up to five generations, have no related runs that are pending (see [Parent and child events](../../core/events/parent-and-child-events.md))

The content of event data varies based on the tasks configured for your Mechanic account. A task that monitors customer events will result in Mechanic storing customer data, for example. Similarly, a task that monitors order events will result in Mechanic storing order data (which includes customer data). However, tasks that simply scan orders or customers in bulk (perhaps on a schedule, or upon request) may not necessarily store order or customer data.

### Runs that wait more than 30 days

A run that has waited in the queue for more than 30 days, or the limit set for your account, is cancelled without running. The wait is counted from the time the run was due, so a run scheduled for a future date is not affected until 30 days after that date.

A cancelled run counts as failed. Its event is deleted 15 days after the event is complete, like any other event.

An [event run](../../core/runs/) that was due before November 17, 2026 (UTC) and is still waiting is not run, and it is not cancelled. This does not apply to an event run that is within a longer limit set for your account. A task run or an action run that has waited more than the limit is cancelled, however long it has waited.

To learn more, see [Maximum wait](../../core/runs/concurrency.md#maximum-wait).

### Shopify bulk operations

When a task starts a [Shopify bulk operation](../../core/shopify/bulk-operations.md), Mechanic waits for Shopify to finish it, and then sends the result to the task.

Mechanic keeps the event that started a bulk operation, and that event's parent events, for at least 35 days after the Shopify action was performed, so that the result can be delivered. This applies even if the event is otherwise complete. After that, the usual 15 day rule applies, and a result that arrives later may not be delivered.

### Inactive accounts

A Mechanic account is inactive when either of the following is true:

* Mechanic has been uninstalled from the store
* The Mechanic account is suspended (for example, when a trial period has ended)

While an account is inactive, Mechanic does not perform its runs.

* When Mechanic is uninstalled, waiting runs are cancelled. This is not immediate, so a run that is due shortly after the uninstall may still be performed.
* When an account is suspended, waiting runs are held for up to 15 days. If the account becomes active again in that time, the held runs are performed, except for a run that was due more than 30 days ago.

When an account has been inactive for more than 15 days:

* New events are recorded, and no tasks are run for them.
* Waiting runs are cancelled without running. This includes runs that were scheduled for a future date.
* Runs cannot be retried.
* Events are deleted 15 days after their latest activity, whether or not they are "complete".

If the account becomes active again, Mechanic processes new events as usual. Events that were deleted while the account was inactive are not restored.

A held run that was due more than 30 days ago is cancelled when the account becomes active again. This is the same rule as in [Runs that wait more than 30 days](#runs-that-wait-more-than-30-days): the time an account spends inactive counts toward the wait. It applies when Mechanic is installed again after it was uninstalled, and when a suspension ends.

It also applies to a store whose Shopify plan was frozen or cancelled. While a store's Shopify plan is frozen or cancelled, Mechanic holds the store's runs. When the plan is reopened, Mechanic performs the held runs, except for a run that was due more than 30 days ago, which is cancelled.

### Examples

#### Immediate deletion

1. A customer creates an account.
2. Shopify sends Mechanic a customer creation event, containing all of that customer's data.
3. A merchant-configured Mechanic task sends that customer an email; no other activity is performed.
4. 15 days later, by policy, Mechanic deletes the customer creation event (which contain the customer's data), and the related runs (which contain everything needed to send them the email).

#### Delayed deletion

1. A store staff member creates a customer order.
2. Shopify sends Mechanic an order creation event, containing the order's data and the customer's data.
3. A merchant-configured Mechanic task is scheduled to run 30 days in the future, at which time it will send a follow-up customer email.
4. 15 days after the order was created, Mechanic checks the order creation event, and discovers that a task run is still pending. The event is not deleted.
5. 30 days after the order was created, the task runs, generating an "email" action run which sends the customer follow-up later.
6. Shortly thereafter, Mechanic checks the order creation event, finds that all related runs have been completed, and deletes the event (which contains the order's data and the customer's data), and the related task and action runs (which contain all details for the customer follow-up email).

#### Recursively delayed deletion

1. A store has an unusual data retention period: their Mechanic account is configured to delete events after 1 day.
2. A customer is tagged "member".
3. Shopify sends Mechanic a customer update event, containing all of that customer's data.
4. A merchant-configured Mechanic task observes this event. Noting the addition of the customer tag, this task checks the both the current event and the last 5 events (keep reading) to ensure that the customer has placed at least 1 order every 24 hours, untagging if they have not. The task observes that there is no parent event, so the only activity it performs is to schedule a follow-up event for 1 day later. The follow-up event's data includes the customer's ID, and their current number of orders.
5. 1 day after the customer was tagged, the task runs again. It queries Shopify for the customer's updated order count. It compares this number with the order count provided by the current event (which it had scheduled for itself earlier). Observing that the customer has placed 1 more order since last time, the task leaves the "member" tag in place, and schedules a follow-up event for 1 day later. As before, the follow-up event's data includes the customer's ID, and their current number of orders.
6. Shortly thereafter, Mechanic checks the original customer update event. It discovers that the event's runs are all completed. It notices that the event has a child event (i.e. the event scheduled in step #3), who also has all of its events completed. It notices that the child event _also_ has a child event (i.e. the event scheduled in step #4), and that this event has a pending run. Therefore, Mechanic does not delete the original event.
7. 2 days after the customer was tagged, steps #4 and #5 are repeated.
8. 3 days after the customer was tagged, steps #4 and #5 are repeated.
9. 4 days after the customer was tagged, steps #4 and #5 are repeated.
10. 5 days after the customer was tagged, steps #4 and #5 are repeated.
11. 6 days after the customer was tagged, step #4 is repeated. However, when Mechanic checks the original customer update event, it finds that the 5 following generations of child events all have completed runs. At this time, the original customer update event is deleted (containing the customer's data), along with its related task and action runs (containing the customer ID and then-current order count). Every day thereafter, until such time as the customer fails to place an order during the previous day, Mechanic will delete one additional event, and its related runs.

#### Deletion after Mechanic is uninstalled

1. A store staff member creates a customer order.
2. Shopify sends Mechanic an order creation event, containing the order's data and the customer's data.
3. A merchant-configured Mechanic task is scheduled to run 90 days in the future, at which time it will send a follow-up customer email.
4. The next day, Mechanic is removed from the store's apps list.
5. 15 days later, because Mechanic has been uninstalled, Mechanic deletes the order creation event _even though_ it is not considered complete.

#### Deletion for a suspended account

1. A store's Mechanic trial period ends, and the account is suspended.
2. Shopify sends Mechanic an order creation event. Mechanic records the event, and holds its run.
3. 10 days later, the store owner subscribes. The account is active again, and the held run is performed.

If the store owner had not subscribed, Mechanic would not perform the held run. Once the account had been suspended for more than 15 days, and the event's latest activity was more than 15 days old, Mechanic would delete the event.

#### A run that waits more than 30 days

1. A task subscribes to an event topic that occurs more often than the store's run queue can process.
2. The queue falls behind. After some time, the oldest waiting runs were due more than 30 days ago.
3. Mechanic cancels each run that has waited more than 30 days. These runs are shown as failed, with a message that says they were cancelled after waiting more than 30 days.
4. 15 days later, Mechanic deletes the events for those runs.
