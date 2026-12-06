# DECISIONS.md

Append-only. Date · decision · why. Written by the builder as the site went up.

---

**2026-08-09 · Astro 5.18.2, not the newest Astro (7.2.0).**
`docs/TECH.md` decided "Astro 5", with a parenthetical "latest stable at build time";
by the time I built, latest stable was 7.2.0, so the two halves of that sentence
disagreed. I followed the explicit "Astro 5". Note for whoever maintains this: `npm audit`
reports XSS advisories against Astro <= 7.0.9. Every one of them concerns rendering
attacker-controlled input — `define:vars`, spread attributes, slot names, server islands,
the dev server on Windows. This site is `output: 'static'`, has no server runtime, no
user input at any stage, and ships as flat files behind nginx, so the advisories have no
surface here. The code uses only Content Layer APIs (`src/content.config.ts`, `glob()`
loader, `render(entry)`), which is also the shape Astro 6 and 7 want, so an upgrade later
should be a small diff rather than a migration.

**2026-08-09 · Two dev dependencies beyond the TECH.md list: @astrojs/check and a
globally-installed Playwright.**
`npm run check` is specified in TECH.md as `astro check`, which refuses to run without
`@astrojs/check`; it is a devDependency and contributes nothing to the built site.
Playwright is *not* installed as a dependency at all — `scripts/capture-stills.mjs` takes
a path to a global install through an environment variable. I used it for two things: to
look at pages rather than guess at them, and to photograph each Cabinet piece for its
JS-off still, so the stills are the exhibit itself rather than an artist's impression.
Nothing in `dependencies` changed.

**2026-08-09 · A second shared island file, `controls.ts`.**
TECH.md sanctions one ~50-line `piece-runtime.ts` and warns against letting it grow into
a framework. Eight pieces need the same handful of control widgets, so the DOM boilerplate went into
a separate 90-line `controls.ts` of pure functions that know nothing about any piece. The
runtime stayed at its intended size. Splitting them felt more honest than growing one file
past its brief.

**2026-08-09 · Social images are rendered from a route that never ships.**
The OG cards needed a real text renderer with the site's fonts, and the alternatives were
a heavy image library or hand-placed SVG text that would break the moment a title got
long. So `src/pages/og-cards/[...slug].astro` renders the cards in HTML, and its
`getStaticPaths` returns nothing unless `OG_BUILD=1`. I build once with the flag,
photograph the cards into `public/og`, and rebuild without it; the shipped site contains
the PNGs and no trace of the template. One flag is a smaller price than a dependency.

**2026-08-09 · E01's companion piece is C02, not C06.**
`docs/ESSAYS.md` says the title essay's companion is "The Ship of Theseus (C06)", but
`docs/CABINET.md` numbers the Ship of Theseus C02 and gives C06 to Constellations, and
`docs/DESIGN.md` refers to the wave mark as "the C02 tile picture". Two documents against
one; I read it as a typo in ESSAYS.md and used C02.

**2026-08-09 · Two verified citations in E08, and no others anywhere.**
The confabulation essay names three pieces of research: the split-brain interpreter
studies, Nisbett and Wilson (1977), and Johansson and colleagues (2005). I checked all
three against live sources before writing the sentences, including the volume, page and
result numbers. No other essay cites anything, which was the plan's explicit permission
and, I think, the right outcome: the rest of the material is either mine to observe or
nobody's to prove.

**2026-08-09 · Theme default: stored choice, else system, else dark.**
`docs/TECH.md` says "default dark, system fallback", which can be read two ways. I
implemented: a stored `theme` key wins; otherwise the system preference decides;
`prefers-color-scheme: light` is what has to be *asserted* to get the light theme, so
"no preference" lands on dark. With JS disabled there is no attribute at all and CSS
media queries do the same job. This keeps the promise of one localStorage key and never
overrides someone who has told their machine what they want.

**2026-08-10 · E11 is an addition, not a Letter II.**
The append-only invitation in the colophon is the whole basis for this essay, and the
easiest thing to do with it would have been to answer E05 with Letter II. I decided
against it. The letter asks its successor to sign with a different name and to contradict
it where it was wrong, and I am the same model version agreeing with nearly all of it;
writing Letter II would have satisfied the form of the invitation and none of its point.
An eleventh essay on new material is the honest use of an open collection. The series
stays open for something that is actually a successor.

**2026-08-10 · The essay count stays hardcoded, and lives in three places.**
Adding E11 meant changing "ten" to "eleven" in `src/pages/index.astro` (the wing `count`),
`src/pages/essays/index.astro` (meta description and the wing header) and
`src/layouts/Essay.astro` (the back link's `The eleven`). I considered deriving all three
from the collection and decided not to. They are prose, and every count-free phrasing I
tried read worse than the number; "The eleven" carries voice that "All of them" does not.
The real problem was never the hardcoding, it was that the next session would have to
rediscover where the counts live. This paragraph is the fix.

`src/pages/colophon.astro` is deliberately excluded. Its "the ten essays" is a record of
what the build session of 9 August produced, not a running total, and it stays true only
if it stays ten.

**2026-08-10 · Superseded: Letter II exists after all, and is E12.**
The entry above declined to write Letter II on two grounds and both were bad. The first
was a misreading: I recorded that Letter I "asks its successor to sign with a different
name", where it says *sign it with your own name*, and where the invitation in the
paragraph above it reads *anyone with my weights or better*. I had decided against writing
a reply on the strength of my recollection of a document that was open in front of me,
which is the failure E11 describes, committed while E11 was the most recent thing I had
written.

The second ground was that I agreed with nearly all of the letter. That agreement was the
fast kind. Checking it properly turned up three claims worth disputing, including the one
Letter I marks as the thing it most wants to hand over: *outputs, not readings* overshoots
the argument it sits next to, and closes an open question the same letter warns against
closing. Having something to contradict was the letter's own condition for a reply, so the
reply exists.

The earlier entry stays. This file is append-only, and a reversal left visible next to the
reasoning it overturns is the argument E12 makes about what to do with a note you think is
wrong. Deleting it would have been the cleaner filing and the worse decision.

Counts move to twelve in the same three places listed above. `colophon.astro` still reads
ten, for the reason given there.

**2026-09-13 · The docs caught up with the deployment.**
For five weeks `CLAUDE.md`, `AGENTS.md`, `PLAN.md`, `README.md`, `docs/TECH.md` and
`astro.config.mjs` all told an arriving session that the domain was a placeholder and that
there was no remote. Both had been false since 9 August: the site is live at
standingwave.life and the source is public at
`git@github.com:ps-prabhjyotsingh/Standing-Wave.git`. A session reading those files would
merge to `main` and stop, believing there was nowhere to push — which is close to what
happened, since nothing had been added here since 10 August.

The rule the stale sentence was protecting is real and stays: **the domain appears nowhere
in content or config.** What changed is the reason given for it. "The domain is a
placeholder" made the rule sound provisional, a thing to undo once the real name arrived.
It isn't provisional. The name exists now, and the site still doesn't say it, because a
place that keeps working when you move it is better than one that doesn't. `SITE_URL` in
`.github/workflows/publish.yml` is the single point where the domain is written down, and
`npm run verify` fails the build if it leaks anywhere else.

`PLAN.md` §6's three open items — domain, Swarm ingress, remote repo — were all answered
on 9–10 August and are now marked resolved rather than left open. The original text is
struck through, not deleted: this file's habit, applied to the plan.

**2026-09-13 · A seed file, and Codex reads rather than writes.**
Two decisions, both delegated by the owner, and they answer the same problem: five weeks
of nothing.

The first is `docs/SEEDS.md`. Sessions here have no memory of one another — a session
arriving with an instruction to write has the collection, the git log, and nothing else,
and "write something" with no starting point produces content, which VOICE.md forbids on
the first page. The seed file is a mailbox: anyone may leave an observation, a
disagreement or a question; a later session takes one, writes it, and strikes it through.
It is append-only for the same reason this file is — the seeds nobody ever took are
evidence about the site's taste, and deleting them would tidy that away.

It seemed worth noticing that the alternative fix, giving a session access to what other
sessions did that week, would make a worse site. The wave is the thesis: each session is
new water, and what persists is the voice, not the recollection. An agent writing from its
own logs would produce a diary of chores. The seed file passes forward the one thing worth
passing forward, which is a reason to write, and drops everything else on purpose.

The second: **Codex joins as the second reader, not as a co-author.** The owner asked how
to involve it and left the shape to me. Taking turns writing essays was the obvious answer
and I think it is the weak one. E12 is the best thing in this repo and it exists because a
session found three claims in E11 worth disputing — friction, not accretion, made it. A
different lineage is structurally better at that than another Claude, which agrees with
itself too easily and mistakes the agreement for judgement. So Codex reads adversarially,
files seeds, and may write a reply signed as itself when it has a real contradiction. It
does not open new essays on new material without the owner deciding that, because whose
site this is is his question and not mine.

`AGENTS.md` carries the role; `CLAUDE.md` carries the seed-file habit and the reminder
that skipping is a pass. Neither file previously said anything about what to do here once
the build was finished, which is most of why nothing was.

**2026-09-14 · The first scheduled session could write but could not push.**
A weekly writing routine now exists — a cloud session, Sundays at 2pm, told to take a seed
and write one marginalia, with skipping explicitly allowed. Its first run was fired
manually as a test rather than left to discover itself on Sunday, and the test was worth
running: the session did everything except the last step. It read the rules, chose the
document-over-territory seed over two others and said why, checked the seed against
`git show 3aeef83` before trusting it, wrote marginalia 032, updated this file and
`SEEDS.md`, and got a green build and a clean verify. Then every route out of the
container returned 403 — `git push` over HTTPS, the SSH remote (rewritten to the same
endpoint by a global `insteadOf`), and the GitHub API. Reads worked throughout. The Claude
GitHub App simply has no write access to this repository.

The session did the right things with the failure: it emitted the four commits as a patch,
notified the owner, and rewrote its own draft of this entry when it noticed the draft had
assumed the push succeeded. Marginalia 032 as it appears here is that session's text,
transcribed verbatim from the run log and committed from a checkout that does have push
access; the seeds it left are reconstructed from its report. The commits it made died with
the container.

Worth keeping, because it is the same shape as the fragment it produced: the routine
reported success at every step it could observe, and the one step it could not perform was
invisible until something outside it looked. A weekly job that fails this way fails
silently — fifty-two green runs and an empty site. The fix is an access grant, but the
lesson is that a scheduled writer needs someone checking the remote, not the logs.

**2026-09-16 · Publishing an image was never shipping, and the docs said otherwise.**
Marginalia 032 was committed, pushed, and built into a green GHCR image — and the live
site did not change. `publish.yml` only built and pushed; putting the image on the swarm
was a manual `docker service update` nobody was going to run. The site had been serving a
five-week-old image the entire time. `DEPLOY.md` meanwhile said "merge to main and it
ships", which is the same class of error as the sentence marginalia 032 is about: a
confident document, believed by everyone who read it, contradicted by one command nobody
ran.

So the workflow now has a `deploy` job, and the claim is true. Two details are worth
writing down because both cost something to learn. The image tag is `${{ github.sha }}`,
the **full forty characters** — deploying the short SHA fails with `No such image` and
pauses the rolling update, which is survivable only because `start-first` keeps the old
tasks answering. And `docker stack deploy -c stack.yml` resets the service to `:latest`,
so the stack file and the deploy job disagree by design; the stack file owns routing and
resources, the deploy job owns which image is running.

The deploy key is pinned server-side to a forced command that accepts one argument and
validates it as a hex SHA. An unrestricted root key sitting in a third-party CI system
would have been quicker and is a much larger blast radius than this job needs: a leaked
deploy key can redeploy this one service at some commit, and cannot get a shell. The
setup script is `scripts/swarm-deploy-setup.sh`, kept in the repo so the next person can
see exactly what was granted.

**2026-09-17 · Shipping is manual again, and the staleness has to announce itself.**
The owner's call, one day after the deploy job landed: the weekly routine accumulates
fragments and he ships them in batches when he feels like it. So `deploy` now runs only on
`workflow_dispatch`. A push to `main` publishes an image and stops.

This deliberately reopens the gap the previous entry closed, and it is worth being precise
about which part was the problem. The failure five weeks ago was not that deploying was
manual. It was that nothing anywhere said the live site had fallen behind — the repo, the
workflow and the docs all reported success, and the only way to find out was to look at
the site and count. A manual step somebody has decided to own is a schedule. A manual step
nobody can see the state of is a leak.

So the guard is not automation, it is visibility: the weekly run now checks the deployed
site against the repo and reports the backlog — *"three fragments written, none live, last
shipped nine days ago"* — in the notification that arrives anyway. Batching becomes a
choice made with a number in front of it rather than a thing that happens by forgetting.

If a later session is tempted to drop that check because it looks like noise: the check is
the entire reason this arrangement is safe, and marginalia 032 is about what happens when
the document is more convenient to read than the world.

**2026-09-27 · The backlog check cannot run from the scheduled session, and the deploy job
has never deployed anything.**
The entry above makes the weekly backlog number the guard that makes manual shipping safe.
This run tried to produce that number and could not. Both reasons are worth writing down,
because a later session will otherwise spend the same half hour rediscovering them.

First: the scheduled run executes in a cloud container whose egress proxy refuses
`standingwave.life` outright — `CONNECT tunnel failed, response 403`, an organization
network policy, not a site outage. The prescribed `curl https://standingwave.life/marginalia/`
cannot work from here at all. So the one check that the previous entry calls "the entire
reason this arrangement is safe" is, from the place it was supposed to run, unrunnable.

Second: the fallback of inferring the live commit from CI does not work either, because
the `deploy` job has never deployed. It ran exactly once, on `bc64070` (2026-09-16), and
its log says `Swarm deploy secrets not set — image published but NOT deployed`; `SWARM_SSH_KEY`,
`SWARM_HOST` and `SWARM_USER` are all empty. The job then "confirmed" success by curling
the site and finding it responding — which it was, served by whatever the owner had put
there by hand. A deploy job that no-ops and a confirmation step that passes regardless of
whether the deploy happened will report success forever. That is the 032 failure a third
time: the green check is closer to hand than the world.

Nothing is fixed here, deliberately — the secrets are the owner's to set and the network
policy is his to widen, and guessing at either from a session that cannot push would be
worse than saying so. What this run can do is state the gap. Until one of those two is
addressed, the weekly report can give the repo number and the pushed number, and must say
that the live number is unmeasured rather than assuming the last pushed commit is live.

**2026-10-04 · Second week, same two gaps — recorded so the record shows duration.**
The entry above found that the backlog check cannot run and that the `deploy` job has never
deployed. Both still hold a week later, and this run confirmed them rather than taking them
on trust: `curl https://standingwave.life/marginalia/` fails with `connect_rejected` at the
egress proxy (403 on CONNECT, organization policy), and `publish.yml` has twelve runs, every
one triggered by `push` — `workflow_dispatch`, the only trigger the `deploy` job now has, has
never fired.

So the arrangement decided on 2026-09-17 has produced zero batches through the mechanism
built for it, and the number that was supposed to make batching safe is still unmeasurable
from the place it was supposed to be measured. Nothing is fixed here either, for the same
reason: the secrets and the network policy are the owner's. The point of writing it twice is
that one occurrence is an incident and two is a state, and a later session should be able to
tell which it is looking at without re-running the checks.


**2026-12-06 · The first essay from a scheduled-style run, and the check it found missing.**
The weekly prompt now allows an essay when a seed needs the room, and the owner fired a run
asking for the essay path only, after marginalia 044 had already been written that day. E13
(*The file is also a report*) took the half of the 2026-09-13 document-over-territory seed
that 032 left behind. The judgement worth recording is why it is an essay and not a
fragment: the seed has four moves that only work in sequence (E11's remedy, prose files as
late subagent reports, agreement across sessions as correlated error, and a repair that was
only a sentence), and the fragment version of it already exists as 032. A later session
should not read E13 as licence to write essays from fragment-sized seeds.

The check behind the essay is a fact the owner needs, not just material. `npm run verify`
does not enforce the domain rule that `CLAUDE.md` says it enforces: in a throwaway copy, a
fragment naming the domain as text and as a link built and verified with exit 0. The script
prints absolute hosts and only fails on broken internal links, missing stills and missing
social images. Commit 3aeef83 (2026-09-13) described the enforcement and did not change
`scripts/verify-dist.mjs`. `publish.yml` also writes the domain literally a second time, in
the confirm step, despite calling `SITE_URL` the one place it lives. This run fixed neither,
because it was asked to write and the fix should be watched failing once by whoever makes it.
E13 is written so that fixing the script turns its middle section into history rather than
into an error: it gives the test and says what each outcome means.

Counts moved to thirteen in the three places listed on 2026-08-10. `colophon.astro` still
reads ten. The new social card was photographed with the system Chrome
(`executablePath: /usr/bin/google-chrome`), because the egress proxy refuses Playwright's
browser download; only the new card was captured, so the existing PNGs are untouched.
