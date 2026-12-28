# Answers

## PR 1 — refresher training

- **Blocker: the rule is invented in code.** "A refresher adds 365 days" is a business rule, and probably the wrong one. Many regimes reset validity *from the refresher date*, or require the refresher within a window before expiry. Ask the client for the rule, then model it on the qualification type (`refresher_interval_months`, an allowed window) instead of a constant in `holding_state`.
- **Blocker: it ignores *when* the refresher happened.** A refresher taken three years ago still adds a year.
- **Should fix: days, not calendar months**, unlike every other validity rule in the engine.
- **Should fix: no tests, and no fixtures cases.** A change to the engine without new cases in the shared fixtures file means the app and server can't be shown to agree.

## PR 2 — a cache table

- **Blocker: a nightly copy is wrong for up to 24 hours.** Someone renewed this morning still shows as expired on the staff page until tomorrow, and a supervisor may pull them off shift. Find out *why* the page is slow first (an `EXPLAIN ANALYZE`, a missing index on `holdings.staff_number`, an N+1 query in the server). Then fix that.
- **Should fix: `CREATE TABLE AS` with `e.*`** silently changes shape when `employees` gains a column, and the codes as a comma-separated string throw away structure the app then has to re-parse.
- **Should fix: it's a schema change without a migration file.** It must go through the migrations folder, or another environment won't have it.

## PR 3 — bulk import

- **Blocker: SQL injection.** `format!` into SQL, with values straight from a CSV file. A name like `O'Brien` breaks it, and a crafted cell can do far worse. Use `$1` placeholders and `.bind`.
- **Blocker: errors are thrown away, and the count lies.** `.ok()` swallows every failure, yet `imported` counts every line, so HR is told 900 were imported when 400 were. Use one transaction, all-or-nothing, and report the failing row (0x0B task 100).
- **Blocker: `fields[3]` panics** on a short line, and the header line is imported as an employee.
- **Should fix: no authentication check is visible.** Bulk-changing staff data needs an admin role, not just any logged-in user.
- **Should fix: "Tested with the HR export"** means real staff data went through a test. Use fake data.

## PR 4 — home screen status

- **Blocker: a second, different validity rule.** `completed_on + 730 days` is not the engine's rule: it ignores calendar months, grace, recency and each qualification's own validity. The screen and the server will disagree. Call the engine (0x09) through the app core.
- **Should fix: `Local::now()`** uses the device's clock and time zone. Pass "today" in from one place, computed in Nairobi time.
- **Should fix: `unwrap()` on the lock** crashes the app (0x0A task 2), and `Vec<(String, bool)>` loses everything the screen should show: *expiring in 5 days* and *in grace* are very different messages from a bare `true`.

## PR 5 — supervisor copies

- **Blocker: personal data to the wrong people, without a decision.** Copying every reminder to supervisors shares one person's training status with someone else, by SMS. That may be fine, but it's a data-protection question for the client, not a code change. Get the decision in writing (and in a decision record) first.
- **Blocker: duplicates.** Supervisor copies bypass the sent-log, so every run re-sends them, and a supervisor with 30 staff gets 30 texts a day.
- **Should fix: errors swallowed with `.ok()`, and copies sent as SMS regardless of the supervisor's channel.** Plan supervisor alerts with the same planner (a digest per supervisor per day is kinder and cheaper), through the same idempotent run.

## PR 6 — offline sync, made with an AI tool

- **Blocker: it loses training records.** `pop_front` takes the record out of the queue *before* the upload. After three failures the loop moves on, and the record is gone, though the description says it stays in the queue. The old code was safe: it looked with `front`, and removed the record only after the upload worked. Go back to that order, and add the retry around the upload.
- **Blocker: the error is swallowed.** A failed upload is printed with `eprintln!`, then the function returns `Ok(sent)`. With the server down, the app gets `Ok(0)` and can't tell the user that nothing was sent. The old code passed the error on with `?`. After the last attempt, return it: `return Err(error)`.
- **Blocker: an engine rule changed, and nobody asked for it.** `today <= valid_until` became `valid_until > today`, so a certificate stops counting *on* its last day, a day early, and someone is taken off shift who shouldn't be. The comment saying the client agreed the rule was deleted too. The description says "No other behaviour changes". Take this file out of the PR. If the rule should change, that's a separate PR with the client's decision behind it, and it needs a test for the last day.
- **Should fix: one test checks almost nothing.** `keeps_records_when_the_server_is_down` never looks at the queue. It only asserts `is_ok()`, which passes *because* the error is swallowed. Assert what the name promises: the result is an error, and both records are still in the queue. That test fails on this code, which is how you know it's worth having.
- **Should fix: the wait doesn't grow.** The description says "waiting longer after each failure", but `RETRY_DELAY` is always 2 seconds. It also waits after the last attempt, when there's nothing left to wait for. Double the delay each time, as in [0x0D task 2](../../0x0D-jobs-alerts/README.md#2-retry-with-backoff-t02_retryrs), or correct the description.
- **Good: `retries_until_the_server_answers` is a real test.** It counts the attempts, so it fails if someone removes the retry, and the paused clock means it doesn't really wait. Tell the author to write the other test like this one.

**Who answers for it?** The person who opened the PR, not the tool. "The AI wrote that part" doesn't answer a review comment. Review it as you would anyone's code: compare each sentence of the description with the diff, and ask the author to explain any line they can't account for.

## How the answers were ordered

Every PR has at least one blocker, and none of them is about style. In a real week of reviews, most of your value is in the first two bullets of each list. Spend your time there, and mark style points as nits or leave them for a formatter.
