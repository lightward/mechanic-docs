---
description: Look up a Mechanic event ID, follow a pending workflow, find a week of failures and test a fix without changing the running Task.
---

# Debug a Task with Claude Code or Codex

An order came in and the carrier never got the dispatch. Did the Task skip it, fail to render, or send a request that the carrier rejected? Start with one event when you have its ID. For a recurring issue, [check the whole week](#find-a-pattern-across-a-week).

## Start with one event

In a project with [Mechanic CLI](../../platform/mechanic-cli.md) 0.4.0 or later, the folder identifies the shop. Give your assistant the event ID. Replace the example below.

```text
What happened on Mechanic event 9361e8cf-c3a1-4c29-bf85-3fd35ac9fc54? Follow related events. Show me the failed step and its evidence. Separate what you know from what you're inferring. Don't retry or change anything.
```

Outside a project, open the [event in Mechanic](../../app/events.md) and choose **Copy prompt for Claude Code or Codex** if available. Paste it in a private workspace. You can also choose **Ask why this failed** to stay in [Ask Mechanic](../../app/ask-mechanic.md#investigate-a-failed-event).

Your assistant can use an existing personal connection. Without one, it can show a Shopify link for just this workflow. Check the shop, event and request name. Share only the evidence you need, such as logs for the affected Task. Choose **Start session** and reply “Approved”. A limited investigation lasts up to 30 minutes. It does not grant publishing access. Data you share can remain in your AI tool after access ends.

## Read the evidence

Here’s an example from a fictional carrier integration.

| Evidence | What it tells you |
| --- | --- |
| Wholesale dispatch rendered successfully | The Liquid ran. Check the actions it proposed. |
| The HTTP action failed with 422 | The carrier rejected the request. The status alone does not explain why. |
| The Task logged `postal_code_present: false` | A missing postal code is a likely cause. |
| The stored response says `destination.postal_code is required` | The carrier confirmed the missing field. Check the original order and the field mapping to find out where it went missing. |
| A child notification is pending | There is no recorded delivery result yet. |

If you shared only logs, the assistant may be unable to see the response body. It should explain that uncertainty. A different Task on the same order can fail for an unrelated reason.

## Follow a workflow in progress

Already linked children are part of the recorded trace. If you’re reproducing a failure or waiting for a callback, say so when you start.

```text
I'm testing this now and waiting for the carrier callback. Follow this workflow for one minute. Tell me what changed and what is still pending. Don't retry anything.
```

Choose **Follow new events in this workflow** in the Shopify review. That approval covers newly linked child events during the session. If a retry starts an independent event, give its new ID. An empty minute means nothing new was observed.

## Find a pattern across a week

Stay in the same project, even if you already use a shop token. For history, [sign in personally](build-a-task-with-claude-code-or-codex.md#connect-through-shopify). A single-workflow approval cannot read other events. Finish that investigation before starting a broader one.

```text
Why has my Mechanic Task “Wholesale dispatch” been failing over the last seven days? Count failed runs out of total runs, group them by cause and show example events. Tell me if the history is incomplete. Don't include customer details or change anything.
```

For example, 12 failures in 200 runs is 6%. Ten requests missing postal codes and two rate limits call for different fixes. Check whether the assistant counted failed Task runs once, excluded unrelated Tasks and reported any missing or pending runs. Only retained events are available.

## Test a fix and stop at the diff

```text
Show me the original behavior. Test a local change that skips dispatch when the postal code is missing. A valid order should still propose exactly one carrier request. Compare both versions on the same inputs and show me the diff. Don't publish, retry, or contact the carrier.
```

Check that the current script matches what you mean to test. A historical run may have used an older version. A sample replaces private values, so it can change which branch runs. If necessary, choose a limited investigation with the specific code and recorded input approved for testing. Shopify reads, if approved, return current data. A preview cannot establish whether the carrier would accept a request.

For an existing Task, ask for a Shopify review of the exact change. **Apply changes** affects future runs immediately if the Task is enabled. A script reversal cannot recall sent emails or undo writes already made in Shopify.

## Look up a command

| Goal | Command in the local project |
| --- | --- |
| See related runs | `mechanic events trace <event-id> --json` |
| Inspect approved logs | `mechanic events show <event-id> --logs --json` |
| Check a stored response with permission | `mechanic events result <action-run-id> --json` |
| Count failures with personal access | `mechanic events history --task "Wholesale dispatch" --days 7 --json` |
| Preview a local Task with a replaced sample using personal access | `mechanic tasks preview <task> --from-event <event-id> --json` |
| End a limited session | `mechanic dev stop` |

For more detail, see the [CLI reference](../../platform/mechanic-cli.md#investigate-an-event) or [direct HTTP access](../../platform/mechanic-task-sync-api.md#read-events).
