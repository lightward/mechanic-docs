# Data

## Residency

Mechanic stores all data in the US, on encrypted volumes provided by Crunchy Data and AWS. Data encryption keys are managed by Crunchy Data.

For more details, see Crunchy Data's [Security](https://www.crunchydata.com/security) documentation.

## Retention of events

Mechanic automatically checks completed events and their runs for deletion. The standard waiting period is **15 days after completion**. This period is fixed for all stores. Cleanup runs in the background and can take longer, especially if other work depends on the event or there is a backlog.

Event history includes the data that triggered an event, the results of running tasks, and the actions they performed. For example, a Shopify order event can include a customer's name, email address, and shipping address. What appears in your history depends on the tasks you use.

An event can stay in your history while a task or action is waiting to run, while a related event still needs it, or while Mechanic is waiting for a result from Shopify.

### Examples

* If a customer signs up and a task sends a welcome email immediately, the waiting period starts when the work finishes.
* If a task sends a follow-up email 30 days later, the original event can still be needed on day 30. If all work finishes that day, the event can become eligible for cleanup around day 45.

### After uninstalling

When you uninstall Mechanic, Shopify revokes the app's access to your store. Mechanic stops pending work and continues automatic event cleanup. You don't need to request that cleanup. Uninstalling doesn't immediately erase existing records. The 15-day waiting period for event history doesn't give a deadline for deleting every copy of customer data.

### Other data and backups

* Tasks can save values separately in the [cache](../cache/README.md). Each write can set a shorter expiry than the default of 60 days.
* The [Files action](../../core/actions/files.md) stores generated file contents separately. They normally expire after one week.
* Task settings, saved examples, and Shopify privacy requests are separate from event history. Avoid including real customer details in task settings and examples.
* If a task sends data to another service, that service controls how long it keeps its copy.
* Encrypted database backups can still contain data after it has been removed from the live service.

You can [contact us](mailto:team@usemechanic.com) to ask about your store's data or request deletion at any time. See our [privacy policy](privacy.md) for the store and owner details we keep to document your relationship with Mechanic.
