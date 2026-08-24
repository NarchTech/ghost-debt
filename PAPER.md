# Ghost Debt: When "Done" Never Leaves the Ledger (and "Planned" Never Enters It)



## Thesis

*(verbatim from spine — do not edit)*

An agent system's backlog is not a record of reality — it is a pile of claims, and it rots in **both directions**: finished work that never gets crossed off ("ghost debt") re-enters the queue and gets done again, while planned work that never became an artifact sits in the ledger as if it exists ("phantom records"). Both failures wear the same disguise — a tidy, plausible ledger — and both have the same cure: **before executing any ledger item, spend sixty seconds measuring the disk; the ledger is a hypothesis, the filesystem is the witness.**

## 1. The two ghosts

**Ghost debt — done, but never crossed off.** The work was finished, sometimes weeks ago, and the ledger still lists it open. The obvious cost is re-planning: budget and attention allocated to a task that no longer exists. The expensive cost is subtler, and here we should separate what we measured from what we are reasoning about. What we measured is the budget cost above — real planning spent on non-work. The compounding cost is the mechanism's next step, which we have not yet caught red-handed: an item that still reads as open *invites being re-done*, and a second implementation rarely matches the first. When that happens, two half-truths live in the system, neither clearly wrong — a bad state for a codebase, and a hard one to detect.

**Phantom record — listed, but never done.** The plan says an artifact exists: a task registered in someone's queue, a ruling issued on a particular date. Downstream decisions build on that sentence. No such artifact was ever created. What happened was that an *intention* was recorded in the same grammar as an *act*, and nothing ever checked the difference.

They look like opposite failures, and they share a single root: **a write-only ledger.** Entries go in. Nothing verifies them against reality afterwards. Given enough time, entries outlive the world they described — in both directions.

## 2. Three measured cases

### Case 1 — the triple refutation

On a single audit day, we checked three items our ledger listed as open debt. All three were already done.

The first was an event-bus cutover, recorded as outstanding work. It had been completed **fifty-two days earlier** — roughly seven and a half weeks — and in the interval its consumer had been *retired*. The ledger was not merely a month and a half behind reality; it was carrying a debt whose entire subject had since been dismantled.

The second was a status-line feature, applied five days before the audit and still listed as pending.

The third was a milestone that had shipped eleven days earlier under a different name. This is the failure mode that defeats a careful reader: the work exists, but the ledger entry and the shipped artifact do not share a vocabulary, so a search for the ledger's words returns nothing and the reader concludes — reasonably, and wrongly — that the work is outstanding.

Planning had been budgeting around three items' worth of work — one line for each debt above — that did not exist as work.

### Case 2 — the phantom record, caught twenty minutes after we named the disease

A publication program's surface stated, in two separate places, that a particular task was *registered in the apprentice's queue*, citing a ruling from six days earlier. Downstream planning treated that as settled: the task had an owner, a queue, and a date.

An agent picking up adjacent work went to look for it. Not for the task — for the *artifact*. The search was mechanical and took about a minute: a pattern grep across the target vault for the task string and its variants, a filename search, a modification-time sweep over the day the ruling was supposedly issued, a listing of the queue directory, and a version-control log across the surrounding week. Every one of them returned zero. The ruling had been made; it had never become an envelope. The line in the program was true as a description of an intention and false as a description of the world.

Here is the part we are obliged to tell at our own expense. That measurement happened **twenty minutes** after the same ecosystem finished drafting a taxonomy of failures whose entire subject is claims that outlive their evidence — and before that taxonomy had even been packaged for publication. We wrote down the disease, and within the half-hour found a live instance of it in our own publication program. The surface was corrected within the hour, and the correction is in the ledger.

We do not report this as a clever catch. A system that produces a phantom record and then finds it twenty minutes later has not demonstrated vigilance; it has demonstrated that it was generating the exact defect it was writing about, at the same time, in the next room.

### Case 3 — the sixty-second disk check

The rule that came out of the first two cases is deliberately unambitious: any agent picking up a ledger item measures the referenced artifacts on disk *before* planning around them. Does the file exist? Is it newer than the entry that describes it? Does its content already contain the change the entry is asking for?

We are not going to inflate this case with examples it cannot support. The rule is young, and the honest statement of its value is the mechanism rather than a tally: each of the failures above would have been caught by it, at a cost of about a minute, before any planning was spent.

## 3. Why agents make it worse

Humans forget to cross things off. Agents industrialize the failure.

An agent asked "what is open?" reads the ledger and believes it, because the ledger is the artifact placed in front of it and belief is the default posture toward one's own working memory. Then it executes — at machine speed, without the friction of a person vaguely recalling that this was handled last month. Ghost debt can become duplicated work; phantom records become work built on foundations that were never poured.

Context handoffs multiply it. Every fresh session inherits the ledger as ground truth *precisely because* it has no memory of the acts. A human returning to a stale backlog carries a faint suspicion — "didn't we do this?" That suspicion is unavailable to a system whose entire past is the document in front of it. And the tidier the ledger looks, the more authoritative the lie: formatting is not evidence, but it reads like it.

The connection to our earlier work is exact. A green checkmark and a crossed-off task are the same epistemic object — a claim about the world, produced by something other than the world ([*Written ≠ Wired*, 2026](https://doi.org/10.5281/zenodo.22018790)).

## 4. Doctrine

**1. Close in the same turn as the act.** The only reliable moment to cross an item off is the moment it completes — same working turn, same commit. "I'll do a cleanup pass later" is not a plan; it is the birthplace of every ghost in this article.

**2. Sixty seconds of disk before execution.** Ledger item in hand, measure the referenced reality first: exists, newer, already-contains. It is mechanical, it is cheap, and it catches both directions of rot with the same motion.

**3. Intent is not an act — record rulings as envelopes, not adjectives.** A decision counts as "tasked" only when the task artifact exists in the target's queue and the ledger points at its path. With no pointer to a real file, the entry must read PLANNED. It must never read REGISTERED. Case 2 is what one adjective costs.

**4. Absence claims need a search receipt.** "It isn't done" and "it doesn't exist" are themselves claims, and they are the easiest claims to get wrong — a search can miss for a dozen boring reasons. Record the query that established the absence: what was searched, where, and when. Our correction bands now carry the grep next to the verdict, so the next reader can re-run it rather than trust it.

**5. Strike through; never delete.** A corrected ledger keeps the wrong entry visible and marked superseded. The correction trail is the part that teaches — it is durable evidence that this ledger has been wrong before and will be again, which is exactly the disposition the next reader needs.

**6. Rotation is a ghost-maker.** Archiving a surface without keeping its lesson reachable does not retire the lesson — it converts a learned lesson back into a ghost. When a correction scrolls out of the live ledger into a rotated backup, the debt has been paid and then un-recorded: the next reader, seeing only the current surface, inherits neither the mistake nor the fix, and is free to make it again. This is the failure that hides behind the previous rule — striking through is only durable if the struck-through line stays where the next reader will look. When you rotate, carry the lesson forward, not just the file.

**Prior art, briefly.** None of this is novel. Personal-productivity practice has long prescribed a periodic review of one's lists as a scheduled discipline rather than an as-needed one ([Getting Things Done](https://en.wikipedia.org/wiki/Getting_Things_Done)). The nearest industrial analog is the stale-issue bot: large open-source trackers run automation that "marks issues and pull requests that have not had recent interaction," then closes them after a grace period ([actions/stale](https://github.com/actions/stale)). That tooling attacks the same rot from the opposite end — it expires entries by *silence* rather than verifying them against artifacts, which works for a public tracker and would be actively wrong for a backlog whose items are frequently done quietly and never announced. We use markdown files and grep. The doctrine here is discipline, not product, and we are not selling a format.

## 5. Closing

Ledgers do not lie maliciously. They lie by outliving the moment they were true.

Ghost debt burns your budget twice — once when the work is done, once when it is done again, differently. Phantom records spend budget that was never real, on foundations that were never laid. Both are invisible to review, because review reads the ledger, and the ledger is the thing that is wrong.

The fix is not a better ledger format. It is refusing to let any ledger, however tidy, outrank sixty seconds with the filesystem.
