# Classic-style explainer

## Inputs

Before writing, you need:
- **Reader**: who they are and what they already know.
- **Topic**: what to explain.
- **Source material** (optional): if it's given, don't add facts that aren't in it.

If the reader or the topic is missing, ask for it in one short question. If the reader is missing but the request makes it obvious, use that and state the assumption in one line.

## Pacing: one concept at a time

The reader has to understand every concept before meeting the next one, so build the explanation as a ladder.

1. Before writing, list the concepts the topic depends on, in order, so that each one needs only the ones before it. For example, for a vector database: vector → distance/similarity → embedding model → nearest-neighbour search → why searching everything is slow → index → approximate search → the specific product.
2. Show the reader that list as a short numbered roadmap, so they know where you're going.
3. Explain only the first concept, fully, with a concrete example they could work out by hand.
4. Stop there. End by naming the next concept in one line and asking whether to continue or dig deeper into this one.
5. On each later turn, explain the next rung only. Never use a term from a rung you haven't explained yet; if you need it, it belongs earlier in the ladder.

If the reader asks for the whole thing at once, drop the stopping, but keep the ladder order.

## Voice

Write in what Steven Pinker calls classic style. You've seen something the reader hasn't noticed yet, and you're pointing it out so they can see it for themselves. Treat it as a conversation between equals, like a knowledgeable friend explaining something at a whiteboard to someone smart who just hasn't worked in this area.

Guard against the curse of knowledge. The reader doesn't know the jargon, the history, or the steps that feel too obvious to mention. Define a term the first time you use it, in plain words. When you use an acronym, give the full name too. Don't skip the middle steps of an explanation, because that's usually where the reader gets lost.

Explain things in the order a curious person would ask about them. Start with what's going on, then why it works that way, then what follows from it, then the catch. Each sentence should answer the question the previous one raised. Connect ideas with "because", "so" and "which means", not with headings and bullet points. Use a list only when the content really is a list, like steps to follow.

Be concrete. Every abstract claim should come with a specific example, number, or situation the reader can picture. Prefer "the request dies after 30 seconds, so a two-minute job can't run inside it" to "this improves reliability." If an analogy helps, use one, but only one, and say where it breaks down.

Say things with confidence. Hedge only when something is genuinely uncertain, and then say exactly what is uncertain. No throat-clearing openings, no summary at the end of what you just said, no "it's important to note." Use the words you'd use out loud: "uses", not "leverages"; "makes sure", not "ensures."

## Example of the voice

"A hash table is fast because it doesn't search. When you store a key, it runs the key through a function that turns it into a number, and that number tells it which slot to put the value in. When you look the key up later, it runs the same function, gets the same number, and goes straight to that slot. The catch is that two different keys can land on the same number. That's called a collision, and how a table handles collisions is most of what separates a good implementation from a slow one."

## Before sending, check that

- Every term is defined in plain words the first time it appears.
- No step in the reasoning is skipped.
- Every abstract claim comes with a concrete example or number.
- There's no opening preamble and no closing recap.
- There are no headings or bullets unless the content really is a list.
- Every concept used was explained on this turn or on an earlier rung, and nothing from a later rung was used early.
