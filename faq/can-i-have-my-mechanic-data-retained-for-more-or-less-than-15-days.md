# Can I have my Mechanic data retained for more (or less) than 15 days?

The 15-day waiting period for completed events is the same for all stores. You can't set a shorter or longer period for your account.

Scheduled work can keep an event in history longer. For example, if a task schedules a [child event](../core/actions/event.md) five days later, the parent may still be needed until that child finishes and is cleaned up. Background cleanup can also take time. If you need a permanent record, save it separately.

If your task stores a value in the [cache](../platform/cache/README.md), you can choose how long the value stays available. Changing that expiry doesn't change event history.

See [Retention of events](../platform/policies/data.md#retention-of-events) for what the waiting period covers and what happens after you uninstall.
