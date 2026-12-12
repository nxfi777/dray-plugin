---
name: dray
description: Use Dray's memory for this question even though the user has paused it. Use only when the user invokes this skill or types /dray themselves; never on your own judgement that memory would help.
---

# Use Dray anyway

The user has paused Dray, and is overruling that for this one question.

Choose the tool for the question directly:

- For a topic, `search_memory` returns facts and semantic/full-text conversation matches.
- For known text, error codes or identifiers, call `recall_conversations` directly
  with `match: "exact"` for a case-insensitive substring of at least 3 characters,
  or `match: "regex"` for a case-insensitive POSIX pattern, such as `ERR_[0-9]+`.
  No preliminary `search_memory` call is needed. Pass `conversation_id` or
  `project` when known; omit both to search all conversations.
- For several independent requests whose inputs are already known, send them
  together in `batch_search_memory` or `batch_recall_conversations`. The server
  schedules concurrent work against available capacity; do not split a batch
  into sequential calls just to obey an item count. Keep result limits focused
  on what the question needs.

Put `/dray` at the front of `query`, with a space before the search text. For
example, a direct pattern lookup uses:

```
tool: recall_conversations
query: "/dray ERR_[0-9]+"
match: "regex"
```

The server strips the marker before searching. Everything after it is an
ordinary query, and every other argument works as usual. In either batch tool,
put the marker in the `query` of **every request**. For a conversation read with
no search text, set `query` to `"/dray"`.

The override is per call and does not carry over. If another call is needed to
answer this question, it needs the marker too. A call without it gets the pause
notice back, which is not an error and not worth retrying blindly.

## What this does not do

It does not unpause Dray. The setting is untouched, this question is the whole
of the exception, and the next message is paused again. Say so if the user seems
to expect otherwise. They can turn off **Pause routine recall** for the connection
in the Dray dashboard, or enable **Let agents use my memory** in the extension's
side panel. The CLI's `dray resume` restarts coding-session capture; it does not
unpause memory access. Only the user chooses to change either setting.

## When not to use this

A paused user is a user who decided their memory should stay out of it. That
decision does not come with an exception for questions you think it would have
answered well.

Use this only when the user invoked it: they ran `/dray:dray`, or their message
contains the literal text `/dray`. Wanting the context is not an invocation, and
neither is a question that obviously depends on their history. If the pause is
getting in their way, tell them it is on and let them decide.
