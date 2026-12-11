# Portfolio candidates

Sanitized highlights swept from weekly digests. Staging only, nothing here is published until promoted into index.html by hand. Raw source lives in the private accomplishments repo.

## Week ending 2026-12-11

**Suggested section:** Case Study

A multi-chapter membership organization's new finance-system integration was ready to launch, but a script that mapped member and relationship identifiers had a subtle field-selection bug that would have let duplicate records accumulate in the back-office system. I held the production cutover until that fix was verified, then rolled it out one chapter at a time rather than switching every chapter at once, checking the first batches before opening it to the rest. The sync was confirmed working in both directions within two days, and I handed the organization's own team and account staff the steps to operate it going forward.

**Suggested section:** Leadership

When a single sign-on identity provider we integrate dozens of client organizations through shipped a major version, I went back through every outside vendor who had, at some point, asked for a sign-in method we'd said no to under the old version. Rather than let a stale answer sit, I reached out to each one with a plain status update and no invented timelines, and before any of those notices went out, I made sure the documentation they'd actually land on was corrected first. I also gave the internal account team a ready-made explainer so they didn't each have to answer the same question separately.

## Peer recognition, mid-September to end of November 2026

**Suggested section:** Leadership

From mid-September through the end of November, internal peer recognition logged eleven acknowledgements from eight different colleagues, plus one additional contribution added to an existing one. The two most frequently applied value tags were collaboration and reliability and stewardship, seven times each, followed by initiative (2). Counts only, taken from the recognition log; no quotes, since a colleague's recognition is internal correspondence.

## Week ending 2026-11-27

**Suggested section:** Case Study

A client's online checkout started failing after the card had already been charged, so payers saw an error, tried again, and were charged twice. The payment package looked like the obvious suspect. I traced every failure back to a single custom field the client had added themselves, whose name collided with a field the package already uses. The fix was removing the client's field rather than waiting on a vendor patch, and I gave the team a quick way to read the processor's transaction reference prefixes so they could tell a real charge from a failed attempt when cleaning up.

**Suggested section:** Case Study

Lead conversion broke at the same time for two unrelated integrations: a recruitment portal and a third party vendor's system. The shared cause was a one-character change. A status value had been renamed with a capital letter, and the managed package that converts leads sets the original lowercase text, so every conversion failed the match. I renamed the value back in place in both the test and production environments, verified each, and handed the steps to the person responsible for the remaining environment.

**Suggested section:** Leadership

A client asked for a sync behavior that turned out to be a hard limit of the finance platform: it files each person under one organization ID per batch, and the request needed two. I named it as a platform limit rather than a configuration problem, held the remaining few hundred records so nothing went in half-correct, and restated the explanation in three lines when the first version didn't land. The bigger outcome was a process decision: integration requests like this one now get scoped and agreed internally before anything is promised to a client, because this one had skipped that step.

## Week ending 2026-11-20

**Suggested section:** Case Study

A national sorority's billing statements and chapter rosters had drifted apart, and the easy read was a single sync bug. I traced it to three separate causes instead, one of them a pending-resignation status that the finance side still treated as billable. My recommendation was to make that status non-billing, with a balance-owed variant so a member who leaves while still owing money keeps receiving statements, and to collect every status the organization actually uses so deactivations sync the way the client expects rather than the way the default mapping assumes.

**Suggested section:** Leadership

I published an internal reference page documenting the known limits of the sync between our CRM and the finance platform: what it carries, what it doesn't, and where the edge cases live. Rather than treating it as finished, I routed it to the account managers on both sides of the integration for review, so the people answering client questions every day can check it against what they actually see. The goal is that those answers stop having to route through me.

## Week ending 2026-11-13

**Suggested section:** Case Study

A platform-wide push to bring multi-factor authentication to our integration service accounts turned into an exercise in removing the cause rather than working around it. A list of roughly two dozen production logins needing MFA narrowed, after a week of mapping what actually depends on what, to about a dozen that need real structural change. For those, the fix isn't bolting MFA onto a shared account; it's replacing the shared login with individually owned ones, which takes away the reason MFA was ever awkward to add in the first place. Along the way I flagged the two failure modes most likely to break a migration like this without anyone noticing until it's too late: automation written to recognize one specific login that silently stops firing for a different one, and a permission template that, depending on how it's licensed, quietly drops two of the most-used data objects from the very accounts doing the migrating.

**Suggested section:** Leadership

Ahead of a platform's documentation cutover, I edited the new version directly rather than letting it publish with what the old version had quietly accumulated. That caught three links that would have broken on cutover day and restored a security-configuration section after confirming with the platform's own team that the underlying values hadn't changed. The more important piece: I got written confirmation that a specific promise the documentation makes to integration partners, that already-integrated clients keep their current login flow even after the legacy version of the app shuts down, will actually hold, rather than letting that assumption ride into a cutover untested.

## Peer recognition, since mid-September 2026

**Suggested section:** Leadership

Since mid-September, internal peer recognition has logged seven acknowledgements from six different colleagues, plus one additional contribution added to an existing one. Across those, the most frequently applied value tag was collaboration (5 times), followed by reliability and stewardship (3) and initiative (2). Counts only, no quotes: the text of a colleague's recognition is internal correspondence, not something that belongs in a public portfolio.

## Week ending 2026-11-06

**Suggested section:** Leadership

A platform vendor's authentication enforcement deadline landed this week, and the work was less about any one fix than about getting a lot of different parties moving in the same direction before it hit. I made sure partner teams and internal product owners had a heads-up the same morning enforcement went live, requested the access needed to move a cluster of client integrations onto a more secure authentication method across nine separate organizations, and set up the follow-on conversations two different internal product teams need to have with their own vendor counterparts about retiring an older connected-app pattern.

**Suggested section:** Case Study

A payment-to-CRM sync failure for one client looked at first like the same bug a payments vendor had just shipped a fix for elsewhere. It wasn't. I traced it instead to a bug in our own trigger logic, a different failure that happened to produce a similar symptom. Separating the two meant the right root cause went to the right owner instead of getting reverse-engineered from a support thread days later, and the vendor case got reopened with the evidence that actually matched what was happening.

## Week ending 2026-10-30

**Suggested section:** Case Study

A third party vendor's bulk Salesforce export testing kept failing, and the working assumption was that they were hitting the daily API request limit. I checked the actual numbers instead of the assumption: the error was a storage limit, not a request limit. I ruled out leftover test data first (the Recycle Bin was empty), then confirmed against real Storage Usage figures. That redirected their fix to the right constraint, and they are now adding test coverage for both limit scenarios so the two failures can't be confused again.

## Week ending 2026-10-23

**Suggested section:** Case Study

A multi-chapter membership organization's member records stopped syncing to the finance platform. I traced it to an inactivated status value on a relationship-type field, which was tripping a validation rule that only lets active types through, and walked the client-facing team through clearing the resulting backlog once the fix was identified.

**Suggested section:** Leadership

A vendor partner's new integration request for an onboarding project came in routed through the client it would ultimately serve, which blurred who actually owned scoping and timing. I reset the intake path so that category of request comes to me directly going forward, then flagged it again when a different contact at the same vendor reached out cold about the same project without going through the new channel.

**Suggested section:** Leadership

An internal workflow-automation setup I'd built for my own documentation updates turned out to be just as useful for a teammate's. I shared it with him this week, and it cut his own documentation-update cycle from taking weeks to taking days.

**Held back, not used today:** a decision this week to move a Salesforce OAuth deadline workstream toward one authentication pattern over another (fits the existing per-client key model with less rework) is still unresolved, waiting on engineering confirmation of where the current token is stored and what depends on it. Revisit once it actually ships, same as the in-flight item held back from the week ending 2026-10-09.

## Week ending 2026-10-16

**Suggested section:** Case Study

Ahead of a historical data migration into a learning-management integration, I ran verification queries against the source and destination record counts before any of it loaded, rather than taking the vendor's export numbers at face value. That check surfaced a duplicate external ID in a file the vendor had resent, the kind of record that would have failed the entire batch if it had gone through unflagged. Confirming counts first turned what would have been a mid-load failure into a five-minute fix before the load ever started.

**Suggested section:** Leadership

A vendor partner building a cross-organization member portal asked for a scoping document and the underlying data to get started. I held both back. The request looked like a standard integration on the surface, but it actually spanned multiple client organizations at once, a different shape of work than our standard process is built around. Before anything goes out externally, it needs to go through internal scoping first, so the commitment matches what we can actually support rather than what looks similar to a request we've handled before.

## Week ending 2026-10-09

**Suggested section:** Case Study

A federated single sign-on system we integrate dozens of client organizations through is deprecating its legacy authentication flow in favor of a more secure standard, moving from an implicit grant to authorization code with PKCE. I drafted both the vendor-facing and client-facing messaging for the change, and rebuilt the full list of affected client organizations and their individual integrations from scratch, cross-checking it against our own CRM in the process, which surfaced data mismatches worth cleaning up before the migration can really get underway.

**Promoted to index.html:** Case Study, "Rebuilding the affected-integrations list from scratch instead of trusting the record."

**Suggested section:** Case Study

For a new client's finance-system rollout, I reused an existing custom-metadata flag pattern instead of flipping the field every other client's sync depends on, letting chapters start syncing into the finance system while still tagged as mid-onboarding. A teammate is rebuilding the portal-access gate around that flag, and we're validating against one chapter before widening the rollout.

**Held back, not used today:** still in flight, no resolved outcome yet (validation against one chapter is ongoing). Revisit once the rollout actually widens.

## Week ending 2026-10-02

**Suggested section:** Case Study

An alumnae-chapter sync gap for one organization traced back to a structural blind spot in how the integration reconciles the two platforms, not a one-off bug. The reconciliation job only re-announces a record when its own source-side copy has changed; if the edit happens on the receiving platform instead, the job has no way to notice the drift and self-correct, so the two sides can stay silently out of sync indefinitely. I walked the mechanism from one member's case up through the pipeline logic to establish that this was not specific to the organization that surfaced it, and filed the defect against the integration itself rather than proposing a workaround scoped to one client.

**Promoted to index.html:** Case Study, "A sync gap that looked like one chapter's problem until the mechanism said otherwise."

## Writing: A permissions error is not always a permissions problem

**Suggested section:** Writing

Swept from a vendor troubleshooting call on 2026-08-26, not a weekly digest. Shorter LinkedIn version staged in the private repo at `linkedin-calendar/candidates/check-the-version-first.md`.

A vendor's integration could authenticate to Salesforce but could not run a single query. Account not supported, contact not supported, organization not supported. By the time I joined the call, the thread had already gone several rounds, and the working theory was that the integration user simply needed more access. One option on the table was to skip the restricted user entirely and buy the vendor a full license.

I asked two questions instead: can you share your screen, and which API version are you calling? The answer was 52. The user they had been given was a restricted integration license, a license type newer than that version of the API. Every request was being evaluated against rules written before that kind of user existed, so the errors were describing a permissions problem that was not really there yet.

Once the version moved forward, the errors changed, and that was the useful part. Each one now named a real, specific gap, and we closed them one object at a time, deliberately, until every query ran. One error we did not fix by granting access. It asked for a setup-level permission that a production integration user does not get, and the vendor's queries never needed it. Once the real gaps were closed, it stopped appearing.

A full license would probably have worked on the first try. It would also have hidden a configuration gap that every future integrator on the same restricted license would walk straight into. Fixing the narrow path once meant it holds for all of them. When the error says access, check what is judging the request before you start handing access out.

P.S. the bonus is we saved the client another $1,800/year in Salesforce license costs for one of their five free API only user licenses they already had sitting available.

**Held back, not used today:** the Writing section is framed as posts archived from LinkedIn. Only a shorter version of this is staged for LinkedIn so far (`linkedin-calendar/candidates/check-the-version-first.md`), not confirmed posted. Hold this longer version until that's actually live, so the portfolio doesn't claim an archive of a post that doesn't exist yet.

## Week ending 2026-09-25

**Suggested section:** Case Study

An organization asked me to review a set of chapter accounts it suspected were duplicated, and the fix on the table was to clear an ID field on the extras. I went through all 32 flagged accounts, confirmed 20 genuine duplicate pairs, separated out 2 tangled special cases, and turned up 15 more unrelated duplicates nobody had flagged. The more useful part was explaining why the proposed fix would not have worked: the sync between the two platforms matches records on both an external ID and email, so clearing one key leaves the other still linking the records. We agreed to hold off on changes until the goal of the cleanup is settled, because the right fix depends on what you are actually trying to solve.

**Promoted to index.html:** Case Study, "32 flagged accounts, and the fix that would not have worked."

## Deep archive sweep, 2026-09-25

Not a weekly digest — pulled from a full quarterly career archive (2021-2026) built the same day, after a GitHub Projects board search turned up a previously undocumented pre-ticketing-system execution log. Full detail, real names, and ticket numbers live in `research/2026-09-25-quarterly-roi-upskilling-archive.md` in the private repo.

**Promoted to index.html:** Leadership, "Defining the categories before there was a system to track any of it" — the origin of a still-used internal taxonomy, roughly twenty pre-2024 vendor integrations that had no searchable record until today, and a trainer/trainee contrast from the same era.

**Held back, not used today:**
- The raw volume figure (roughly twenty integrations across two vendor platforms) could support its own Case Study with more room to breathe, if a future pass wants to build out situation/approach/outcome beats rather than a single Leadership paragraph.
- Everything about the current comp/title conversation and the stalled internal upgrade programme is explicitly excluded — that's live, unresolved, and internal by nature, not portfolio material regardless of how it's worded.

**Suggested section:** Case Study

A member sync duplicate-detection bug was quietly rejecting valid relationship records for a specific membership type, one built around a lifetime status rather than a renewing one. My first hypothesis was that the sync used an insert instead of an upsert, but building out real test data disproved that within an hour, which redirected the investigation before it burned days chasing the wrong fix. The actual cause turned out to be in how the platform's deduplication key gets constructed for that membership type, a defect that had only surfaced for one organization so far but was structurally certain to hit every other organization using that same membership type as the platform scaled. I built the diagnostic queries, documented the mechanism, and staffed the fix to engineering instead of patching around it organization by organization.

**Promoted to index.html:** Case Study, "Ruling out the obvious cause before it burned a week chasing the wrong fix."

**Suggested section:** Leadership

An individual's access issue had been bouncing between people for weeks, with repeated manual account fixes that kept failing to stick. The real cause was that the person had multiple unlinked login accounts in the underlying billing platform, so every fix landed on an account they were not actually using to log in. Once I understood why the patch did not hold, I stopped recommending it, routed the actual fix to the team that owns account linking, and flagged that anyone else in that organization with more than one chapter affiliation was probably hitting the identical problem. A fix that has to be reapplied is not a fix. Catching that early meant the effort went toward the systemic cause instead of patching the same account a third time next month.

**Promoted to index.html:** Leadership, "Fixing the cause instead of reapplying the patch."

## Week ending 2026-09-11

**Suggested section:** Case Study

A sync had been quietly skipping about fifty member records, and it turned out not to be a configuration problem at all. Those records qualified for sync through a background recalculation, and the platform does not stamp that kind of change as a real edit, so an incremental sync keyed on modification time never saw them. I forced the timestamp to bring the backlog through, then wrote up the pattern so the same symptom could be recognized elsewhere instead of re-diagnosed one group at a time. The fix took an afternoon. Naming the class of bug was the part worth keeping.

**Promoted to index.html:** Case Study, "Fifty records a timestamp-based sync was never going to see."

**Suggested section:** Case Study

Members of one organization were getting locked out of a third party platform, and the vendor's matching logic was the reason: it identified people by email address rather than by the permanent member ID. That holds up until someone has more than one login or changes their email, which in a membership organization is not an edge case. I wrote the explanation in language the client-facing team could send along without translating it first, and split the next steps explicitly between us, the client, and the vendor so nothing stalled in the gap between three parties. The open question I am still holding the vendor to: whether their fix actually switches to the permanent ID, or just refreshes the stored emails and recreates the same problem a year from now.

**Promoted to index.html:** Case Study, "The lockout that will come back unless the fix changes the right thing."

**Suggested section:** Leadership

A reporting gap kept resurfacing because everyone assumed it was a defect waiting on a fix. It was not. The qualification field the sync depends on is packaged, and it structurally cannot return the records in question. I said so plainly instead of leaving room for a fix that was never coming, and got agreement that the manual process is the long term answer for that organization rather than a stopgap. Calling a permanent limitation permanent is less satisfying than promising a fix, and a great deal more useful to the people planning around it.

**Promoted to index.html:** Leadership, "Naming a permanent limitation instead of promising a fix."

**Suggested section:** Leadership

Two access requests landed the same week and both got a no. A vendor asked for admin level access to a production org; they are getting a dedicated named login scoped to what they actually need instead. Separately, an organization wanted member statements routed to a shared officer inbox, which would have quietly broken the link between a person's login and their own record. Neither no was the popular answer in the moment. Both were cheaper than the incident that follows the yes.

**Promoted to index.html:** Leadership, "Two no's in the same week, both cheaper than the yes."
