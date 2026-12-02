# State transitions

A software factory is a system in which agents, meaning programs driven by a language model, do software work, and ordinary code around them decides which work gets done and checks the result. This document explains how that code keeps track of where every piece of work stands, and how one piece of work finishing causes the next to start.

The concepts, in dependency order:

1. Item: a thing the factory keeps track of
2. State transition: one change to an Item
3. Transition table: which changes are legal
4. Transition function: the one place a change can happen
5. Transition log: the record of every change
6. Rules: what a change causes
7. The model: every table, written down

The running example is a factory that reviews pull requests on a repository called `payments-api`.

## 1. Item

An Item is a record of one real thing the factory cares about, together with the state that thing is in. Pull request 412 on `payments-api` is an Item. Its state might be `not_reviewed`.

The pull request itself lives on the code host, so the Item is the factory's own note about it: which pull request, which version of it, and how far the factory has got with it. The version matters because a pull request changes. If the author pushes a new commit, it is the same pull request but different code, so the Item stores the latest commit hash, say `a1b2c3`, as its version.

## 2. State transition

A state transition is one move of one Item from one state to another, such as pull request 412 going from `not_reviewed` to `reviewed`.

The factory needs two things from transitions. It needs to know what happened, so that a week later you can ask how pull request 412 came to be marked reviewed and get an answer. And it needs to react, so that an Item entering a state can cause the next piece of work. The next three sections are the three parts that deliver this: a table that says which moves exist, a function that performs them, and a log that remembers them.

## 3. Transition table

The transition table lists, for each type of Item, the states it can be in and the moves between them that are legal. It is data, not logic.

```ts
const transitionTable = {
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

Read each pair as "from, to". The `initial` state is the one a brand new Item enters.

Writing a table for a new Item type takes three steps.

1. List the states. A state is worth having only if something different should happen because the Item is in it. `not_reviewed` earns its place because it means a review is owed. A state like `review_in_progress` usually does not, because that fact already lives on the Task doing the review.
2. List the moves, and for each one name the event that causes it. `not_reviewed` to `reviewed` is caused by a review ending in approval. `reviewed` to `not_reviewed` is caused by a new commit. A move you cannot name a cause for should not be in the table.
3. Check that no state is a dead end by accident. From every state there should be a move out, unless the state really is final.

The table earns its keep by what it refuses. Suppose an agent, through a bug or a confused model, tries to mark a pull request `reviewed` when it is in `changes_requested`. That pair is not in the table, so the move is rejected and the mistake surfaces at the moment it is made, with the agent's name on it. Without the table, the state would simply be overwritten and you would find out later, if at all.

It is fine for the table to live in code at first. It only needs to be a database table once you want to change it without deploying.

## 4. Transition function

The transition function is the one function in the whole codebase that is allowed to change an Item's state. Nothing else writes the state column, and that includes agents. An agent that wants to move an Item calls this function through a tool.

It does four things inside a single database transaction, which means the database guarantees that either all four happen or none do.

```ts
async function transition(itemId, to, actor, proof) {
  return db.transaction(async (tx) => {
    const item = await tx.items.lockById(itemId)
    assertAllowed(transitionTable, item.type, item.state, to) // 1. is this move legal?

    await tx.items.update(itemId, { state: to })              // 2. change the state

    await tx.transitionLog.insert({                           // 3. record that it happened
      itemId, itemType: item.type,
      from: item.state, to, actor, proof, at: now(),
    })

    await runRules(tx, { ...item, state: to })                // 4. generate the next work
  })
}
```

The `actor` is whoever caused the move: an agent, a person, or a piece of code acting on its own. The `proof` is a link to whatever shows the move was justified, such as a test run. `lockById` reads the Item and holds a lock on its row until the transaction ends, so two callers moving the same Item at once are handled one after the other, and the second sees the state the first left behind.

The single transaction is what makes the factory safe to kill at any moment. Suppose steps 2 and 4 were separate, and the process died between them. Pull request 412 would sit in `not_reviewed` forever with no review on its way, and nothing in the system would know. With one transaction, a crash leaves the pull request either untouched or fully moved with its review already queued.

The rule that nothing else writes state is the part that takes discipline. If one tool somewhere sets the state directly, that change has no log row and fires no Rules, and the factory's picture of the world quietly stops matching the world. When you adopt this function in an existing system, the first job is to find every place state is written and route each through it.

Where a transition depends on a fact that can be measured, the caller should measure it and not take an agent's word. Whether tests pass is decided by running them and reading the result. The agent can say they pass, but what gets passed as `proof` is the run.

## 5. Transition log

The transition log is a table with one row for every transition that has ever happened. Rows are added and never updated or deleted.

Because every change goes through the function, and the function always writes a row, the log is complete by construction. Reading the rows for one Item in time order gives you its whole history: who moved it, from what, to what, when, and on what evidence. Reading across Items answers questions about the factory itself. The share of pull requests that go from `not_reviewed` straight to `reviewed` tells you how often work is right first time. The gap between an Item entering a state and leaving it tells you where work waits.

The current state still lives on the Item. The log is kept alongside it, not instead of it, so that "what state is this in?" stays a single cheap lookup.

## 6. Rules: what a change causes

A Task is one finite piece of work: "review pull request 412 at commit `a1b2c3`". It waits in a queue, a worker claims it, and it ends with an outcome from a short fixed list such as `approved` or `changes_needed`. A Task is where an agent does its job.

A Rule is one line of data that says: when an Item of this type enters this state, create this Task.

```ts
const rules = [
  { itemType: 'pull_request', to: 'not_reviewed', enqueue: { queue: 'review', taskType: 'review_pull_request' } },
]
```

`runRules`, which step 4 of the transition function calls, finds the Rules that match the Item's type and new state and inserts a Task for each one.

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

So nobody decides to create a Task. A state changes, a Rule matches, and a Task appears in the same transaction. The review agent does not know where pull requests come from, and whatever put the pull request into `not_reviewed` does not know that reviews exist.

The `key` is what stops the same work being queued twice. It is built from the Task type, the Item and the Item's version, and the tasks table has a uniqueness constraint on it, so a second insert with the same key does nothing. A new commit changes the version, which changes the key, which is why a new commit gets a new review and a repeated event does not. A worker that picks up a Task for an older version than the Item now has should drop it, because the code it was asked to review has been replaced.

When a Task ends, the code running the worker turns its outcome into the next transition: `approved` moves the pull request to `reviewed`, `changes_needed` moves it to `changes_requested`. That goes through the transition function like everything else, so it is logged and can fire further Rules. This is the loop the whole factory runs on: a transition creates a Task, and the Task's outcome causes a transition.

The transition table and the Rules answer different questions, which is why they are kept apart. The table says what may happen to an Item. The Rules say what must happen next because it did. You can add a Rule, such as a security scan whenever a pull request enters `not_reviewed`, without touching the table or any agent.

Agents can still create a Task by hand when they find something no Rule covers. Any step that must always happen belongs in a Rule, because a Rule cannot forget.

## 7. The model

**Item**

| Field | Meaning |
|---|---|
| `id`, `type` | Identity and Item type |
| `externalId` | The thing's name in the outside world, for example `payments-api#412` |
| `version` | Its current version, for example a commit hash |
| `state` | Current state |
| `payload` | Whatever details agents need |

Unique on (`type`, `externalId`).

**Transition table**

| Field | Meaning |
|---|---|
| `itemType` | Which Item type this entry is for |
| `initial` | The state a new Item enters |
| `allowed` | The legal (`from`, `to`) pairs |

**Transition log**

| Field | Meaning |
|---|---|
| `id`, `at` | Identity and time |
| `itemId`, `itemType` | Which Item moved |
| `from`, `to` | The move |
| `actor` | The agent, person or code that caused it |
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
