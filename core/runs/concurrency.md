# Concurrency

In general, Mechanic will process as many [**runs**](./) simultaneously as possible. This means that multiple tasks subscribing to the same event topic are very likely to execute simultaneously, when such an event occurs.

To protect the health of the system and to ensure performance for every store on the platform, Mechanic have several **concurrency** limits, defining the conditions in which Mechanic will perform runs simultaneously.

{% hint style="info" %}
In most cases, an inefficient run queue is best addressed by combining or reorganizing tasks, improving [Shopify API usage efficiency](../shopify/api-rate-limit.md) (converting REST requests to GraphQL is often helpful), or by making judicious use of [event filters](../../platform/events/filters.md).

It can be also useful to temporarily disable a task responsible for the backup; doing so will cause Mechanic to instantly fail its enqueued runs when they come up for processing, but it will not fail those task runs ahead of time.
{% endhint %}

## Limits

Each store's Mechanic account has a fixed run queue size. This limit controls how many runs Mechanic will perform simultaneously for your store. With a limit of 2, this could mean 2 events, or 2 tasks, or 1 event and 1 tasks and 0 actions, or any other combination of runs. Additional runs will be performed as the preceding runs complete.

{% hint style="info" %}
Related FAQ: [Can my Mechanic concurrency limit be raised?](../../faq/can-my-mechanic-concurrency-limit-be-raised.md)
{% endhint %}

## Maximum wait

A run that has waited in the queue for more than 30 days, or the limit set for your account, is cancelled without running. The wait is counted from the time the run was due, so a run [scheduled](scheduling.md) for a future date is not affected until 30 days after that date.

A cancelled run is shown as failed, with a message that says it was cancelled after waiting more than 30 days. It can be [retried](retries.md) while its event is still listed. A retried run joins the back of the queue, and its 30 days start again.

An [event run](./) that was due before November 17, 2026 (UTC) and is still waiting is not run, and it is not cancelled. This does not apply to an event run that is within a longer limit set for your account. A task run or an action run that has waited more than the limit is cancelled, however long it has waited.

A queue reaches this limit when it is more than 30 days behind, or when an account becomes active again after its runs were held. If your queue is falling behind, see the advice at the top of this page.

For how this affects data retention, see [Runs that wait more than 30 days](../../platform/policies/data.md#runs-that-wait-more-than-30-days).

## Tips

* Use GraphQL to query Shopify, to keep your data usage efficient. (To learn more, see [Interacting with Shopify](../shopify/).)
* For options for ordering execution of runs, see [Ordering](ordering.md).
