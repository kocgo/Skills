# Trigger

A software factory is a system in which agents, meaning programs driven by a language model, do software work, and ordinary code around them decides which work gets done and checks the result. A Trigger is the part of that system that notices something happened in the outside world and brings it in.

A Trigger only makes sense once you know what it feeds, so this explanation goes in dependency order:

1. Item: a thing the factory keeps track of
2. State transition: how an Item changes, and how to write one
3. Rule and Task: how work gets generated
4. Trigger: how Items arrive from outside
5. The model: every table, written down
6. A firing, step by step
7. What to leave out of a first version

The running example is a factory that reviews pull requests on a repository called `payments-api`.

## 1. Item

An Item is a record of one real thing the factory cares about, together with the state that thing is in. Pull request 412 on `payments-api` is an Item. Its state might be `not_reviewed`.

The pull request itself lives on the code host, so the Item is the factory's own note about it: which pull request, which version of it, and how far the factory has got with it. The version matters because a pull request changes. If the author pushes a new commit, it is the same pull request but different code, so the Item stores the latest commit hash, say `a1b2c3`, as its version.

Each type of Item has a small, fixed set of states. For a pull request, three are enough to start: `not_reviewed`, `reviewed` and `changes_requested`.

## 2. State transition

A state transition is one move of one Item from one state to another, such as pull request 412 going from `not_reviewed` to `reviewed`.

The factory needs two things from transitions, and both come from the same decision. It needs to know what happened, so that a week later you can ask how pull request 412 came to be marked reviewed and get an answer. And it needs to react, so that an Item entering a state can cause the next piece of work. You get both by allowing exactly one function in the whole codebase to change an Item's state. Nothing else writes the state column, and that includes agents.

You write transitions in two parts. The first is data: for each Item type, the moves that are legal.

```ts
const transitions = {
  pull_request: {
    initial: 'not_reviewed',
    allowed: [
      ['not_reviewed', 'reviewed'],
      ['not_reviewed', 'changes_requested'],
      ['changes_requested', 'not_reviewed'],
      ['reviewed', 'not_reviewed'],
      ['not_reviewed', 'not_reviewed'], // a new version arrived before review
    ],
  },
}
```

The second is the function. It does four things inside a single database transaction, which means the database guarantees that either all four happen or none do.

```ts
async function transition(itemId, to, actor, proof) {
  return db.transaction(async (tx) => {
    const item = await tx.items.lockById(itemId)
    assertAllowed(item.type, item.state, to)          // 1. is this move legal?

    await tx.items.update(itemId, { state: to })      // 2. change the state

    await tx.transitionLog.insert({                   // 3. record that it happened
      itemId, itemType: item.type,
      from: item.state, to, actor, proof, at: now(),
    })

    await runRules(tx, { ...item, state: to })        // 4. generate the next work
  })
}
```

The single transaction is what makes the factory safe to kill at any moment. Suppose steps 2 and 4 were separate, and the process died between them. Pull request 412 would sit in `not_reviewed` forever with no review on its way, and nothing in the system would know. With one transaction, a crash leaves the pull request either untouched or fully moved with its review already queued.

The `actor` is whoever caused the move: an agent, a person, or a Trigger. The `proof` is a link to whatever shows the move was justified, such as a test run. The log is never updated or deleted, only added to, so reading the rows for one Item in time order gives you its whole history.

## 3. Rule and Task

A Task is one finite piece of work: "review pull request 412 at commit `a1b2c3`". It waits in a queue, a worker claims it, and it ends with an outcome from a short fixed list such as `approved` or `changes_needed`. A Task is where an agent does its job.

A Rule is one line of data that says: when an Item of this type enters this state, create this Task.

```ts
const rules = [
  { itemType: 'pull_request', to: 'not_reviewed', enqueue: { queue: 'review', taskType: 'review_pull_request' } },
]
```

`runRules`, which step 4 above calls, finds the Rules that match the Item's type and new state and inserts a Task for each one.

```ts
async function runRules(tx, item) {
  for (const rule of rules.filter(r => r.itemType === item.type && r.to === item.state)) {
    await tx.tasks.insertIfAbsent({
      key: `${rule.enqueue.taskType}:${item.id}:${item.version}`,
      queue: rule.enqueue.queue,
      type: rule.enqueue.taskType,
      itemId: item.id,
      status: 'queued',
    })
  }
}
```

So this is how Tasks are generated: nobody decides to create them. A state changes, a Rule matches, and a Task appears in the same transaction. The review agent does not know where pull requests come from, and whatever put the pull request into `not_reviewed` does not know that reviews exist.

The `key` is what stops the same work being queued twice. It is built from the Task type, the Item and the Item's version, and the tasks table has a uniqueness constraint on it, so a second insert with the same key does nothing. A new commit changes the version, which changes the key, which is why a new commit gets a new review and a repeated event does not. A worker that picks up a Task for an older version than the Item now has should drop it, because the code it was asked to review has been replaced.

When the Task ends, the code running the worker turns its outcome into the next transition: `approved` moves the pull request to `reviewed`, `changes_needed` moves it to `changes_requested`. That goes through `transition` like everything else, so it is logged and can fire further Rules. Agents can still create a Task by hand when they find something no Rule covers, but any step that must always happen belongs in a Rule, because a Rule cannot forget.

## 4. Trigger

Everything so far explains what happens once an Item exists. A Trigger is how it comes to exist without a person typing a request.

A Trigger is a standing instruction, in code, of the form "keep watching this source, and tell the factory about anything new". The one in the example says: every five minutes, ask the code host for pull requests on `payments-api` that are new or have new commits. For each one it finds, it makes sure there is an Item at the right version in its initial state. That is all it does. The Item entering `not_reviewed` fires the Rule, the Rule creates the review Task, and the Trigger never hears about any of it.

A Trigger is not a Task, even though it is tempting to build it as a Task that never finishes. A Task ends and has an outcome. A Trigger has neither. It is switched on or off, and each time it runs it either finds something or doesn't. Keeping them as separate things means your queue never contains work that is permanently "in progress".

A Trigger also never uses a language model. "What is new on this repository since I last looked?" has exactly one correct answer, and an API call returns it. A model would make the answer slower, more expensive and occasionally wrong. If you want judgement about what was found, such as ignoring pull requests that only bump a dependency, that is a Task created by a Rule after the Item arrives.

There are two kinds worth building first. A **watcher** polls an outside system, as above. A **schedule** has no outside system and simply fires on a timer, creating one Task each time, such as a nightly clean-up. A third kind, a webhook, is one where the outside system calls the factory the moment something happens. It does the same job as a watcher without the polling delay, and it needs the factory to be reachable from outside.

## 5. The model

These are the five tables the pieces above need, with only the fields a first version uses.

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

**Item**

| Field | Meaning |
|---|---|
| `id`, `type` | Identity and Item type |
| `externalId` | The thing's name in the outside world, for example `payments-api#412` |
| `version` | Its current version, for example a commit hash |
| `state` | Current state |
| `payload` | Whatever details agents need |

Unique on (`type`, `externalId`).

**Transition log**

| Field | Meaning |
|---|---|
| `id`, `at` | Identity and time |
| `itemId`, `itemType` | Which Item moved |
| `from`, `to` | The move |
| `actor` | The agent, person or Trigger that caused it |
| `proof` | Link to the evidence, if any |

**Rule**

| Field | Meaning |
|---|---|
| `itemType`, `to` | The state change it reacts to |
| `enqueue` | The queue and Task type to create |

**Task**

| Field | Meaning |
|---|---|
| `id`, `queue`, `type` | Identity and routing |
| `itemId` | The Item it works on |
| `key` | Unique. Stops duplicates |
| `status` | `queued`, `claimed`, `done` or `failed` |
| `outcome` | Set when done, from a fixed list per Task type |

Rules and the allowed-transition lists can live in code at first. They only need to be tables once you want to change them without deploying.

## 6. A firing, step by step

A firing is one run of one Trigger. A small loop wakes every minute, finds the enabled Triggers whose interval has elapsed, and fires each.

For a watcher, a firing goes like this.

1. Call the adapter with the Trigger's config and cursor. The adapter is a plain function that knows one source. It returns the events since the cursor, oldest first, and a new cursor that covers them. An event here is "pull request 412 is at commit `a1b2c3`".
2. For each event, look up the Item by type and external identifier.
   - No such Item: create it, then `transition` it into its initial state.
   - The Item exists at the same version: do nothing.
   - The Item exists at an older version: store the new version, then `transition` it back to its initial state.
3. Save the new cursor and set `lastSuccessAt`.

The order of steps 2 and 3 is what makes a crash harmless. If the process dies partway through step 2, the cursor has not moved, so the next firing gets the same events again. The ones already handled now match an Item at the same version and fall into the "do nothing" case. Nothing is missed and nothing is doubled.

One decision has to be made when a Trigger is first switched on. If `payments-api` already has forty open pull requests and the cursor starts empty, the first firing reports all forty and the factory queues forty reviews. That is rarely what anyone wanted, so by default the cursor starts at "now" and the Trigger sees only what arrives afterwards. Reading the backlog should be something you ask for.

A schedule firing is simpler because there is no source and no cursor. It inserts one Task from the template, with a key built from the Trigger and the scheduled time, so a firing that gets retried cannot create the Task twice.

If the adapter throws, the firing stores the message in `lastError`, leaves the cursor alone and tries again at the next interval.

## 7. What to leave out of a first version

Each of these solves a real problem, but not one a single-user, single-process factory has on day one. Add each when its reason appears.

- **Approval before a Trigger goes live.** Add when someone other than the person asking can create Triggers, or when agents create them unprompted.
- **Locking so two processes cannot fire the same Trigger.** Add when you run more than one process.
- **A table with one row per firing.** Add when `lastError` stops being enough to debug with.
- **A cap on Items created per hour.** Add the first time a Trigger floods the queue.
- **Pausing a Trigger after repeated failures, and alerting when one goes quiet.** Add when a Trigger failing unnoticed would cost you something.
- **Webhooks.** Add when polling delay matters and the factory can receive inbound calls.
