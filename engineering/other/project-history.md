# Hypomnema project history

## On the name

*Hypomnema* (Greek ὑπόμνημα, plural *hypomnemata*) is the ancient term for a personal notebook of gathered material — quotations, observations, reflections assembled from the outside world for later rereading. Marcus Aurelius’s *Meditations* is the canonical example. Foucault revived the term in his late work to describe the practice of constituting oneself through accumulated external material — tools one returns to, not a diary of internal feelings.

The fit to this project is near-literal: a hypomnema is a reachable substrate of things read, heard, or thought. That is exactly what this daemon builds from the user’s vault.

During early design the project was carried under the working name `mdkb` (Markdown Knowledge Base). Earlier notes and chat histories may still reference that name.

The CLI binary is `hmn`. The crate is `hypomnema`. Pronunciation: roughly *hi-POM-nih-muh* in English, *hoo-POM-nay-mah* in Greek.

## What Hypomnema is not

It is not the vault bridge it started as. The original framing — “an application projects its truths to a Markdown vault and reconciles user edits back into its database” — turned out to be a different and much harder problem (bidirectional sync, conflict resolution, last-known-synced tracking, ownership models). That problem belongs to a CRDT-based system (Hexist, in this author’s case), not to a daemon over a filesystem.

Hypomnema is the smaller, generic thing that fell out of asking “what would still be useful even without the bidirectional half?” The answer turned out to be: a lot. Probably enough to live as its own project with its own users.

## How we got here

Five conceptual moves, each one narrowing the scope:

**The full vault bridge** was sketched as a bidirectional sync between an application’s database and an Obsidian vault — the application’s truths projected as Markdown files, user edits to those files reconciled back into the database. A series of sibling design docs explored the hard parts: ownership boundaries, conflict resolution, atomic writes, change detection, decoupling from the application.

**The off-the-shelf experiment** showed that wiring up existing tools (obsidian-local-rest-api + an MCP wrapper + an agent framework) failed in recognizable, predictable ways — exactly the failure modes the sibling docs predicted. The diagnostic value was high; the result was unusable.

**The PKB landscape survey** revealed that the Markdown-files-on-disk storage model is largely an Obsidian-and-friends thing. The dominant trend in new PKB tools is CRDT-based (AFFiNE, Anytype, Logseq’s transition). Markdown remains the lingua franca for *export*, even when it’s not the storage format. This made the bidirectional bridge feel even more like Obsidian-specific work that wouldn’t generalize.

**The scope-down to read-only** asked: what does the bridge become if the application doesn’t try to write back? The answer turned out to be cleaner than the full version — no conflict resolution, no manifest mapping, no atomic-write dance, no three-way merge. Just indexing and search.

**The bridge-as-service refinement** moved the indexing into the bridge itself rather than relying on each consumer to chunk and embed via its own retriever. This made the bridge useful to any consumer (Claude Code, skills.sh packages, ad-hoc CLI use, other agent hosts). It also made the bridge a long-running service rather than a library, which had real architectural implications.

Hypomnema is the artifact at the end of those five moves. The sibling docs that preceded it remain useful as historical context — they’re the design space that Hypomnema chose a small corner of.
