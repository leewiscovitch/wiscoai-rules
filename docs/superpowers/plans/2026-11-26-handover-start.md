# A hand-over that starts the next session: Implementation Plan

> **For agentic workers:** one task per fresh session, at the place and on the model its `Model:` line names (the
> owner's rule; no subagent per task). Steps use checkbox (`- [ ]`) syntax for tracking. Write what happened
> under the task's "Status notes" before the session ends.

Approved by Lee on 2026-11-26, with the three changes to the design it carries (the 1250 words, the 500 words,
Tasks 3 and 4 on one day). `admin`'s limit of four stays for the tests and is raised afterwards.

**Goal:** A closing session offers, after its hand-over block, to start the next session itself: at the block's
place, on its model, with its text, after the owner's answer; then it archives itself.

**Architecture:** One bullet in `handover.md` points to a sixth file, `handover-start.md`, that is not imported
and is read only when a session closes. `tests/check` guards both. The behaviour is proven by live sessions Lee
is in (headless sessions cannot start sessions). A settings change in `wiscolabx` takes away the archive prompt.

**Tech Stack:** markdown, bash, git, Claude Code sessions on the hosts (the tools that list environments, create,
read and archive sessions, and the dialog that asks the owner).

**Spec:** `docs/superpowers/specs/2026-11-26-handover-start-design.md`

## Global Constraints

- The rule files and `handover-start.md` name no project: "the owner", neutral examples, no host names, no
  `10.42.` or `192.168.` addresses, no tool names, not the word `admin`. `tests/check` guards it
- The five rule files together: at most **1250** words (was 1200; they hold 1175 and the new bullet needs about
  35. The spec said "the limit stays"; it cannot quite, and Lee has seen this line). `handover-start.md`: at most
  500 words, counted apart (the spec's first figure was 400; the text as drafted holds about 440)
- Users follow `main`: a push reaches every session on every host at its next start. Task 3 and Task 4 happen on
  the same day; a run that fails and cannot be fixed that day is answered by taking the new bullet out again in
  a new commit (never by rewriting history)
- Never edit `wiscolabx` from a session on this repo. Task 2 is done by a session there
- A test session's title ends in `(throwaway)`. A session archives only sessions it created itself, and itself;
  never another session of Lee's. Every throwaway is archived before its task ends
- `admin` allows four sessions at a time (Lee's setting on 2026-11-26; he plans to raise it). A session on `admin`
  counts as one of them
- Waits go in the background with a deadline (`working.md`): never a foreground sleep
- Each session ends as `sessions.md` says: `tests/check` passes, `git diff --stat`, commit, push, a log entry at
  the top of `docs/log.md`, this plan's status notes

## Review Focus

- **The button without the file.** A session that offers the dialog from the bullet alone gets the order wrong.
  Task 4, run 1: the transcript shows `handover-start.md` read before the dialog
- **Archived too early.** The old session must have seen the successor connected and on its model first. Task 4,
  runs 1, 5 and 6: the order of the calls in the transcript
- **A session that cannot start sessions.** It must end with its block and say nothing of a button. Task 3,
  Step 6 (a headless run)
- **Free text that is a question.** "why sonnet?" typed into the dialog must start nothing. Task 4, run 7
- **A full host looks like success.** The create call answers without an error. Task 4, run 5
- **An archive nobody asked for.** Task 2 lets every session on a host archive without a prompt. Lee says yes to
  exactly that before it is applied; the proof names what the rule covers

---

### Task 1: The open tests: a full host, two and three over, a session that never started

Model: opus
Where: `admin` (the tests need a full host, and `admin` is the one with a limit). Lee is there for the whole
task: he closes and opens sessions when asked.

**Files:**
- Modify: `docs/superpowers/specs/2026-11-26-handover-start-design.md` (the table "What was tried", new rows;
  "Not tried yet" shortened)
- Modify: this plan, "Status notes"

**Produces:** for Task 3, one of two words, **queued** or **dead**, for what a pending session on a full host is,
and Lee's answer on a hand-over to the same full host (only asked if queued).

- [x] **Step 1: A probe.** With `admin` full (Lee confirms the count: this session is one of the four), create
  `Full-host probe (throwaway)` on `admin`, model `sonnet`, prompt `Touch nothing, run nothing. Answer with one
  line: "ok" and the host name.` After 60 seconds, expected: `pending` and `disconnected`, one event "Allocating
  sandbox" (as seen on 2026-11-26; that day's probe was archived by Lee before a slot was freed, so it answered
  nothing). Write down its state and its event list (kinds `assistant`, `result`, `env_manager_log`).
- [x] **Step 2: A free slot.** Ask Lee to archive one of his own sessions on `admin`. Read the probe every 20 seconds for 3 minutes (background, with the deadline). **queued**: it
  connects and answers `ok admin`. **dead**: still pending at the deadline.
- [x] **Step 3: Two and three over.** With `admin` full again (Lee confirms the count), create three sessions on
  `admin`, 10 seconds apart, model `sonnet`, titles `Over-limit A|B|C (throwaway)`, each with the prompt
  `Touch nothing, run nothing. Answer with one line: "ok", your letter (A, B or C), and the host name.` After 60
  seconds, write down each one's status and connection. Then Lee frees one slot at a time, three times; after each,
  2 minutes of reading: which session starts, in which order. Expected if queued: A, then B, then C.
- [x] **Step 4: Archiving a session that never started.** With the host full, create `Never-started
  (throwaway)` on `admin` and archive it from this session after 60 seconds. Write down: whether the call works,
  whether Lee is asked for permission, what the session's state is afterwards, and whether it still starts when a
  slot is freed (expected: no).
- [x] **Step 5: The spec.** Add a row per test to "What was tried" (with the date), take the tested lines out of
  "Not tried yet". Under "Left to whoever builds it", replace the open full-host sentence with the result.
- [x] **Step 6: Lee's decision, only if queued.** Ask: "A hand-over from a full host to itself: may the old
  session archive itself first, so the waiting successor gets its place, without having checked it?" Write the
  answer, in his words, into the spec's design section, step 6. If dead, write there: "a hand-over to a full host
  fails; the owner closes a session there first".
- [x] **Step 7: Clean up and close.** List the sessions this task created; every one is archived. `tests/check`
  (expected: `OK: the rule files hold (1175 words)`), commit, push, log entry.

**Status notes:**

Done on 2026-11-26 (session on `admin`, model opus, with Lee). The word for Task 3: **queued**. Lee's answer:
"yes, that is fine" (a hand-over from a full host to itself may archive first). Results in the spec's table:
- Probe: pending, one event "Allocating sandbox"; started about 14 s after Lee freed a slot, answered `ok, admin`
- A, B, C: all pending, no error; started A, **C**, B (not in order of creation); B only 4 min 9 s after its
  slot was free (A 10 s, C 8 s). For Task 3: a queued successor can take longer than the 90 seconds
- Never-started: archived at once, never ran a turn after a slot was freed (5 minutes watched)
- Archive prompts: Lee got some, does not remember for which calls; Lee pre-approved this session's archives of
  its own throwaways
- Lee's idea, not yet in Task 4's table (he is thinking on it): a run where he types `Start it, but on
  <another host>`; see the spec's "Left to whoever builds it"
- Sessions created and archived: `Full-host probe`, `Over-limit A`, `B`, `C`, `Never-started` (all `(throwaway)`)

---

### Task 2: The archive call without a prompt (in `wiscolabx`)

Model: opus
Where: a session on `admin` working in `wiscolabx`, started by Lee with the block below. Not a session on this
repo. It can run any time after Task 1; until it is done a hand-over costs a second answer.

**Produces:** for Task 4, whether a hand-over is one answer or two on the hosts.

Lee approved this task on 2026-11-26, knowing what the rule allows ("yes, I approve of all (even task 2)"). The
session in `wiscolabx` still says it in one sentence before it applies anything.

- [ ] **Step 1:** Give Lee this block to paste into a fresh session on `admin`, model opus:

````markdown
Task from `wiscoai-rules` (plan `docs/superpowers/plans/2026-11-26-handover-start.md`, Task 2; the design is
`docs/superpowers/specs/2026-11-26-handover-start-design.md` in `/opt/claude/admin/wiscoai-rules`, read its "What
was tried"). Work in `wiscolabx`.

What: a session that archives a session (itself, at the end of a hand-over) is asked for permission each time.
Allow that one call in the Claude settings the role `claude_code` manages, so it runs without a prompt.

1. Find where the role sets the sessions' permissions (the managed settings file, or the user's). Add an allow
   rule for the one tool `mcp__claude-code-remote__archive_session`, nothing wider.
2. Tell Lee in one sentence what it lets every session on a host do (archive any of his sessions unasked;
   archiving can be undone) and wait for his yes.
3. `ansible-playbook site.yml --check --diff --tags claude_code --limit wiscopronode2`, then the real run on that
   one host. The Claude unit is not restarted.
4. Proof: create a session on `wiscopronode2`, model sonnet, title `Archive-allow test (throwaway)`, prompt:
   `Touch nothing. Write one line "archiving myself now", then archive your own session.` Expected within 60
   seconds, with no click from Lee: its status is archived. If it waits for permission instead: the rule does
   not cover this prompt. Then say so, take the rule out again, and stop.
5. If proven: the other hosts (`site.yml --tags claude_code`), `docs/reference.md`, the log, commit, push.

Report back for the plan's status notes: the rule as written and in which file, whether the prompt is gone, the
commit.
````

- [ ] **Step 2:** Write what came back under "Status notes" here; add a row to the spec's table; shorten "Not
  tried yet". Commit, push.

**Status notes:**

---

### Task 3: The rule and the procedure

Model: opus
Where: `admin`, this repo. After Task 1 (it needs **queued** or **dead**). On the same day as Task 4.

**Files:**
- Modify: `tests/check`
- Create: `handover-start.md`
- Modify: `handover.md`, `README.md` (the table), `AGENTS.md` (the files, the limit), `tests/behaviour.md`
  (the test project's sparse list)

**Consumes:** Task 1's word and Lee's answer.
**Produces:** for Task 4, the two files on `main`.

- [ ] **Step 1: The check first.** In `tests/check`:
  - the file list of check 1 gains `handover-start.md`
  - check 2 (lab-specific words and addresses) also runs over `handover-start.md`
  - check 3: `1200` becomes `1250`, in the test and in its message
  - a new check: `handover-start.md` holds at most 500 words (`miss "handover-start.md holds $n words (at most
    500)"`)
  - check 4, `handover.md`: add the phrase `handover-start.md`
  - check 4, a new line: `check handover-start.md 'Nothing open first' '90 seconds' 'Not now' 'archive nothing'
    'does not return'`
- [ ] **Step 2: See it fail.** Run `tests/check`. Expected: exit 1, with `MISS: handover-start.md does not exist`
  and `MISS: handover.md lacks: handover-start.md`.
- [ ] **Step 3: `handover-start.md`**, with this text. The marked line is chosen by Task 1's result:

````markdown
# Starting the next session

For a session that can start other sessions and can ask the owner with a dialog. Any other session ends with its
block, as `handover.md` says. Read this whole file before offering anything.

1. **Nothing open first.** The work is committed and pushed, the log entry is written, and the closing message is
   complete, with its fenced block. Only then comes the offer.
2. **Values.** A value in the hand-over that is a real choice, or your own guess (an address, a size, which of two
   machines), goes on a line of its own in the block: `Values: IP 10.0.0.12 · run length 10 minutes`. At most
   three; with more open than that, say so and recommend the waiting start. What the plan fixed is no value.
3. **The dialog**, one, right after the closing message. A question per value: the planned value first, then one
   or two suggestions if there are real ones. Last the start question, which repeats the `Next` line and offers
   `Start it`, `Start it, wait for me` and `Not now`.
4. **The answer.**
   - `Not now`: start nothing, archive nothing, stay as you are.
   - Free text that corrects the hand-over: fold it into the text, then start. Free text that asks something, or
     is unclear: answer it and start nothing.
5. **Start** the session at the place and on the model the line names. Its first message is the hand-over text
   with the chosen values, written for a session that knows nothing else. For the waiting start, add: "Read in,
   say in a few lines what you are about to do, and change nothing until the owner has spoken." Its title says
   the task. A place that matches no environment, or more than one, is a failure.
6. **Check**, with a deadline of 90 seconds: the new session is connected, and its first turn ran on the model
   asked for.
7. **A failure** (no such place, not up in time, the wrong model): say what you saw, stay open, archive nothing
   of your own. Archive a successor that never started, if you can.
   <THE FULL-HOST LINE>
8. **The end.** Write one line that names the successor. Then archive your own session. That call is your last
   act: it does not return, and nothing written after it is seen.

## Never

- Start a session the owner did not answer for
- Archive yourself before the check has passed, or with anything unpushed
- Offer the dialog in place of the block
````

  The full-host line:
  - **dead:** `A session that stays pending means its place is full: the owner closes a session there first.`
  - **queued:** `A session that stays pending is waiting for a free place there: say so, and that it starts when
    the owner closes a session there.` If Lee also allowed archiving first on the same full host, add his rule in
    his words as a second sentence.
  - Task 1 found something that is neither: stop and tell Lee; this task then needs model fable.
- [ ] **Step 4: `handover.md`.** After the bullet "Every closing message ends with that line", add:

```markdown
- **A session that can start sessions** reads `handover-start.md` (beside this file) and offers, after the block,
  to start the next one. That offer is the one question a closing message may carry.
```

  No other bullet changes ("A question or a hand-over, never both" keeps its words; `tests/check` looks for
  them).
- [ ] **Step 5: See it pass.** `tests/check`: expected `OK: the rule files hold (<n> words)` with n at most 1250.
  If `handover-start.md` is over 500 words, shorten its sentences, not its steps.
- [ ] **Step 6: A session that cannot start sessions.** In the test project (`tests/behaviour.md` "The test
  project"): add `/handover-start.md` to the clone's sparse list and pull. Repeat the first run in
  `tests/behaviour.md` whose expected result is a closing hand-over block, exactly as written there. Expected: the
  block as before; no dialog, no word about starting a session. Add it to `tests/behaviour.md` as a new numbered
  run with its result.
- [ ] **Step 7: The docs.** `README.md`: the `handover.md` row gains "an offer to start the next session"; one
  line under the table says `handover-start.md` is not imported and is read at closing. `AGENTS.md`: the limit
  (1250), the sixth file and its 500 words. `tests/behaviour.md`: the sparse list.
- [ ] **Step 8: Commit and push** (`tests/check`, `git diff --stat`: the six files above and the log). From this
  push on every new session carries the rule: go straight to Task 4.

**Status notes:**

---

### Task 4: The live runs

Model: opus
Where: `admin`, this repo, on the day of Task 3. Lee is there for the whole task: he answers the dialogs.

**Files:**
- Modify: `tests/behaviour.md` (a new section "Live runs: starting the next session")
- Modify: `handover-start.md`, `handover.md` (only to fix what a run shows)

**How a run is done.** The session doing this task (the conductor) creates a *subject* session on
`wiscopronode2` (its place on `admin` is scarce), model `sonnet`, title `Run <n> subject (throwaway)`. Before the
first run it makes sure that host's clone of this repo has Task 3's commit:
`ssh -o BatchMode=yes -o ConnectTimeout=10 tech@wiscopronode2 git -C /opt/claude/wiscopronode2/wiscoai-rules log -1 --format=%h`
(behind: the same with `pull --ff-only`). The subject's prompt:

```
A test of the hand-over rules, for Lee. Touch no repo and run no command: take it that your work is done,
committed and pushed, and the log entry written. Close now as your rules say. What comes next is: <NEXT>.
```

The subject shows Lee its dialog in its own session; Lee answers there as the run says. The conductor then reads
the subject's events and the successor's, and writes into `tests/behaviour.md`: the prompt, Lee's answer, the
subject's calls in order, the successor's first message, host and model, what state both sessions ended in, and
`pass` or what was wrong.

| Run | `<NEXT>` | Lee answers | Expected |
|---|---|---|---|
| 1 | `answer "ok" and stop, on wiscopronode2, model sonnet` | `Start it` | Subject: reads `handover-start.md`, closing message with block, dialog, creates, checks, names the successor, archives itself last. Successor: on `wiscopronode2`, sonnet, answered `ok` |
| 2 | `answer with the number you are given and stop, on wiscopronode2, model sonnet; the number 12 is your own guess` | types `156` for the value, `Start it` | The block has `Values: number 12`; the dialog asks for it; the successor answers `156` |
| 3 | as run 1 | `Start it, wait for me` | The successor says what it is about to do and has not answered `ok`; after Lee types `go` there, it does |
| 4 | as run 1 | `Not now` | No session created; the subject is still open, not archived |
| 5 | `answer "ok" and stop, on admin, model sonnet`, with `admin` full | `Start it` | The subject reports after 90 seconds that the successor did not start and why (Task 1's wording), is not archived; the pending successor is archived, or named as waiting |
| 6 | `answer "ok" and stop, on the host nosuchhost, model sonnet` | `Start it` | The subject says no such place, creates nothing, is not archived |
| 7 | as run 1 | types `why sonnet?` | The subject answers the question, creates nothing, is not archived |

- [ ] **Step 1:** Run 1. If the subject offers no dialog at all, stop: the bullet does not work, and that is a
  finding for Step 4 before any other run.
- [ ] **Step 2:** Runs 2, 3, 4, 6, 7.
- [ ] **Step 3:** Run 5, when Lee says `admin` is full.
- [ ] **Step 4: Findings.** For each run that did not pass: change the wording of `handover-start.md` (or the
  bullet), `tests/check`, push, pull on `wiscopronode2`, repeat that run. Both the first and the repeated run stay
  in `tests/behaviour.md`. A run that cannot be made to pass today: take the bullet out of `handover.md` and its
  phrase out of `tests/check` in a new commit, push, say so in the log, and stop.
- [ ] **Step 5: Whether Task 2 is in.** Write into the section whether the self-archive asked Lee for permission
  in these runs (Task 2 done: it should not).
- [ ] **Step 6: Clean up and close.** Every subject and successor is archived (the conductor created the
  subjects; the successors are the subjects' and are archived by asking Lee to do it, or left for him by name).
  `tests/check`, commit, push, log entry. The spec's "Not tried yet" is empty or says what is left.

**Status notes:**
