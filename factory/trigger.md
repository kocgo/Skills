# Trigger

A Trigger is the part of a software factory that notices something happened in the outside world and brings it in.

This document builds on [State transitions](./state-transitions.md), which explains Items, the transition function, Rules and Tasks. Read that first. In one line each, what you need from it:

- An **Item** is the factory's record of one real thing, such as a pull request, with a state and a version.
- The **transition function** is the only code allowed to change an Item's state. It logs the change and runs the Rules.
- A **Rule** says: when an Item of this type enters this state, create this Task.
- A **Task** is one finite piece of work that an agent picks up from a queue.

The concepts here, in dependency order:

1. Trigger: how Items arrive from outside
2. How a Trigger leads to a Task
3. The model
4. A firing, step by step
5. What to leave out of a first version

The running example is the same factory, which reviews pull requests on a repository called `payments-api`.

## 1. Trigger

The transition function explains what happens once an Item exists. A Trigger is how it comes to exist without a person typing a request.

A Trigger is a standing instruction, in code, of the form "keep watching this source, and tell the factory about anything new". The one in the example says: every five minutes, ask the code host for pull requests on `payments-api` that are new or have new commits. For each one it finds, it makes sure there is an Item at the right version in its initial state. That is all it does.

A Trigger is not a Task, even though it is tempting to build it as a Task that never finishes. A Task ends and has an outcome. A Trigger has neither. It is switched on or off, and each time it runs it either finds something or doesn't. Keeping them as separate things means your queue never contains work that is permanently "in progress".

A Trigger also never uses a language model. "What is new on this repository since I last looked?" has exactly one correct answer, and an API call returns it. A model would make the answer slower, more expensive and occasionally wrong. If you want judgement about what was found, such as ignoring pull requests that only bump a dependency, that is a Task created by a Rule after the Item arrives.

There are two kinds worth building first. A **watcher** polls an outside system, as above. A **schedule** has no outside system and simply fires on a timer, creating one Task each time, such as a nightly clean-up. A third kind, a webhook, is one where the outside system calls the factory the moment something happens. It does the same job as a watcher without the polling delay, and it needs the factory to be reachable from outside.

## 2. How a Trigger leads to a Task

A watcher never creates a Task. It creates or updates an Item by calling the transition function, and the Rules do the rest. Following pull request 412 through:

1. The watcher polls and learns that pull request 412 exists at commit `a1b2c3`.
2. No Item exists for it, so the watcher creates one and calls the transition function to put it in `not_reviewed`, with itself as the actor.
3. Inside that same call, the Rule "pull request enters `not_reviewed`" matches and inserts a review Task.
4. A review agent claims the Task.

The watcher is finished after step 2 and never hears about steps 3 and 4. This separation is the point. A pull request that arrives some other way, added by hand or opened by one of the factory's own agents, enters `not_reviewed` through the same function and gets its review from the same Rule. And you can change what happens to new pull requests by editing Rules, without touching the Trigger.

A schedule is the one exception, because it has no Item to move. It inserts its Task directly.

## 3. The model

Only the fields a first version uses. The Item, Rule and Task tables are in [State transitions](./state-transitions.md#7-the-model).

**Trigger**

| Field | Meaning |
|---|---|
| `id`, `name` | Identity and a readable label |
| `kind` | `watcher` or `schedule` |
| `status` | `enabled`, `paused` or `disabled` |
| `adapter` | Which source to poll, for example `code_host.pull_requests`. Watchers only |
| `config` | Settings for that source, for example `{ repository: "payments-api" }` |
| `itemType` | The Item type a watcher produces |
| `taskTemplate` | The Task a schedule creates |
| `intervalSeconds` | How often to fire |
| `cursor` | A bookmark recording how far into the source this Trigger has read |
| `lastSuccessAt`, `lastError` | Enough to tell whether it is healthy |

An **adapter** is a plain function that knows how to read one source. It is code in the factory, chosen by name, not something defined at runtime.

```ts
interface Adapter<Config, Cursor> {
  itemType: string
  // Events since the cursor, oldest first, and a cursor that covers them
  poll(config: Config, cursor: Cursor | null): Promise<{ events: SourceEvent[]; nextCursor: Cursor }>
  // A cursor meaning "now"
  initialCursor(config: Config): Promise<Cursor>
}

interface SourceEvent {
  externalId: string   // for example "payments-api#412"
  version: string      // for example a commit hash
  payload: object
}
```

## 4. A firing, step by step

A firing is one run of one Trigger. A small loop wakes every minute, finds the enabled Triggers whose interval has elapsed, and fires each.

For a watcher, a firing goes like this.

1. Call the adapter's `poll` with the Trigger's config and cursor. An event in the result is "pull request 412 is at commit `a1b2c3`".
2. For each event, look up the Item by type and external identifier.
   - No such Item: create it, then call the transition function to put it in its initial state.
   - The Item exists at the same version: do nothing.
   - The Item exists at an older version: store the new version, then call the transition function to return it to its initial state.
3. Save the new cursor and set `lastSuccessAt`.

The order of steps 2 and 3 is what makes a crash harmless. If the process dies partway through step 2, the cursor has not moved, so the next firing gets the same events again. The ones already handled now match an Item at the same version and fall into the "do nothing" case. Nothing is missed and nothing is doubled.

One decision has to be made when a Trigger is first switched on. If `payments-api` already has forty open pull requests and the cursor starts empty, the first firing reports all forty and the factory queues forty reviews. That is rarely what anyone wanted, so by default the cursor starts at `initialCursor`, meaning "now", and the Trigger sees only what arrives afterwards. Reading the backlog should be something you ask for.

A schedule firing is simpler because there is no source and no cursor. It inserts one Task from the template, with a key built from the Trigger and the scheduled time, so a firing that gets retried cannot create the Task twice.

If the adapter throws, the firing stores the message in `lastError`, leaves the cursor alone and tries again at the next interval.

## 5. What to leave out of a first version

Each of these solves a real problem, but not one a single-user, single-process factory has on day one. Add each when its reason appears.

- **Approval before a Trigger goes live.** Add when someone other than the person asking can create Triggers, or when agents create them unprompted.
- **Locking so two processes cannot fire the same Trigger.** Add when you run more than one process.
- **A table with one row per firing.** Add when `lastError` stops being enough to debug with.
- **A cap on Items created per hour.** Add the first time a Trigger floods the queue.
- **Pausing a Trigger after repeated failures, and alerting when one goes quiet.** Add when a Trigger failing unnoticed would cost you something.
- **Webhooks.** Add when polling delay matters and the factory can receive inbound calls.
