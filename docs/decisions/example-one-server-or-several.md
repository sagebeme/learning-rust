# Example: one server for TWA, or several?

> **This is a worked example, not one of your records.** It has no number, and it shows what a finished record looks like. Read it before you fill in 0002 to 0004.

- **Status:** example
- **Date:** the day the team agrees
- **Decided by:** the names of the people who agreed

## Context

TWA's server stores staff records, answers transfer checks and sends reminders. Should that be one program or several?

- A **monolith** is one program that does everything.
- **Microservices** are several small programs, each doing one job, that talk to each other over a network. Each one usually keeps its own data.

Splitting code into crates is not the same thing. `twa-engine`, `twa-db` and `twa-server` are three crates, but they are built into **one** program. When the server calls the engine, that's an ordinary function call, with no network in between.

What we know today: the team is small, the client is still working out the rules, and there are about 800 staff.

## Options considered

- **One server, tidy inside.** One program to release and one database. The crates keep the code apart, and the layer rules test keeps it that way.
- **Several services**, for example staff records, the rules engine and alerts. This helps when several teams block each other, when one part needs far more computers than the rest, or when one part must keep working while another is broken. We have none of those problems today, and we would pay for it every day:
  - A network call can be slow or fail. A function call inside one program doesn't have that problem.
  - One database transaction can't simply cover two services with their own databases.
  - There is more to release, watch and keep secure.

**Where splitting would be a mistake: Amina's transfer.** Moving her to Cargo changes her department *and* writes an audit row. In 0x0B, one transaction saves both or neither. Put staff records and the audit log in separate services, and the first save can work while the second fails. Amina has moved, and nothing says when or why. We'd have to write extra code to notice and repair that.

## Decision

We will build **one server, with one database**, and keep it tidy inside with crates.

Our rule of thumb: start with one tidy program, and split off a part only when you can name the problem the split solves.

Two parts of TWA already run apart from the server. Each has a reason:

- **The app** runs on people's phones and computers because it must work offline. It has its own copy of the engine, so it can check Amina's gaps from synced data with no connection. If the engine were a service, the app would lose that. The server still has the final say on records.
- **The 06:00 job** will be a second small program, started by a timer. It uses the same crates and database, and we release it together with the server. If it crashes, the server keeps answering. It isn't a microservice: it has no data of its own, and nothing calls it over a network.

## Consequences

- **Easier:** one release, one set of logs to read, and changes that are saved together or not at all.
- **Harder:** a bad release or a crash can stop every part of the server at once. A slow report can slow down transfer checks too.
- **To watch:** crates only help while people respect them, so the layer rules test must stay in CI.

**We'll look at this again if:**

- sending alerts gets its own team, or other company systems need to send alerts through it too. Alerts would be the first part to split off: sending is already a separate step, behind the `AlertSender` trait.
- one part, such as big reports, needs far more computing power than the rest, and we have measured it.
- two teams keep waiting for each other before they can release.

"It's more modern" is not on the list.

## How to explain it to the client

"We're building one server rather than many small ones, because it's quicker to build, and a person's records are always saved together. The app keeps working at a station with no signal, and the morning reminders run separately, so a problem there doesn't stop the server. If one part outgrows the rest, we can move it out then."

**Read more:** Martin Fowler's [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) and [Microservice Trade-Offs](https://martinfowler.com/articles/microservice-trade-offs.html).
