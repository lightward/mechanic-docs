# Data

## Residency

Mechanic stores all data in the US, on encrypted volumes provided by Crunchy Data and AWS. Data encryption keys are managed by Crunchy Data.

For more details, see Crunchy Data's [Security](https://www.crunchydata.com/security) documentation.

## Retention of events

Mechanic automatically checks completed events and their runs for deletion. The standard waiting period is **15 days after completion**. This period is fixed for all stores. Cleanup runs in the background. Related work can keep an event in use longer.

Event history includes the data that triggered an event, the results of running tasks, and the actions they performed. For example, a Shopify order event can include a customer's name, email address, and shipping address. What appears in your history depends on the tasks you use.

An event can stay in your history while a task or action is waiting to run, while a related event still needs it, or while Mechanic is waiting for a result from Shopify.

### Examples

* If a customer signs up and a task sends a welcome email immediately, the waiting period starts when the work finishes.
* If a task sends a follow-up email 30 days later, the original event can still be needed on day 30. If all work finishes that day, the event can become eligible for cleanup around day 45.

### After uninstalling

When you uninstall Mechanic, Shopify revokes the app's access to your store. Mechanic stops pending work and continues to clean up event history automatically. You don't need to request this cleanup.

As part of Shopify's store erasure process, Mechanic clears your cache after confirming that the app is still uninstalled.

### Other data and backups

* Mechanic automatically deletes [cached values](../cache/README.md) when they expire. By default, each value expires 60 days after its last update. Tasks can set a shorter expiry.
* Files created by the [Files action](../../core/actions/files.md) expire after one week. Mechanic deletes their contents during automatic cleanup.
* If a task sends data to another service, that service's retention policy applies to its copy.
* Encrypted database backups expire on a rolling schedule, automatically removing older copies of deleted data.

You can [contact us](mailto:team@usemechanic.com) to ask about your store's data or request deletion at any time. See our [privacy policy](privacy.md) for the store and owner details we keep to document your relationship with Mechanic.
