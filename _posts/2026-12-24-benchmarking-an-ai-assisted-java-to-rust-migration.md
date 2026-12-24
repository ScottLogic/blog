---
author: pedwin-scottlogic
title: The Benchmark That Lied, and the Numbers That Didn't
summary: |
  After migrating a Java game server to Rust with AI assistance, a quick benchmark seemed to show Rust was three times faster. Rerunning it minutes later told the opposite story. Here's what that taught me about measuring a migration, and what actually held up once the noise was gone.
category: Artificial Intelligence
tags:
  - AI
  - Rust
  - Performance
---

I'd just finished migrating the server side of an internal project (a competitive coding game platform) from Java to Rust with the help of an AI agent. I thought everything was done: tests passing, UI reconnected, same API surface. The obvious next question was whether it had actually been worth it, so I built a small benchmark harness to find out. Build both servers, fire the same deterministic set of 50 bot games at each (same bot rosters, same maps, same concurrency) and record timing, memory, and reliability.

In normal use, the server would be running on `$CLOUD_PROVIDER`, but for the sake of expedience I was just going to run the benchmarks on my trusty development laptop (itself due for a refresh). One difference from production worth knowing up front: there the Java server uses PostgreSQL, but out of the box it runs against an in-memory H2 database, which keeps game data inside the Java process. That's what the benchmark used, so it probably accounts for some of the memory gap you'll see below.

The first run told me everything I expected. It was also, it turned out, mostly rubbish.

---

## 1. One Benchmark Run isn't a Benchmark

### Problem

Here's what the first pass produced, averaged across 50 games at a concurrency of 5:

| Metric | Java | Rust |
|---|---|---|
| Avg game duration | 6.122s | 2.091s |
| p95 game duration | 26.387s | 7.908s |
| Max game duration | 50.282s | 8.15s |
| Avg RSS under load | 817.4 MB | 199.2 MB |

What I expected: Rust comfortably ahead. What I got: Rust three times faster on average, with a much shorter tail, and roughly a quarter of the memory.

As a sanity check before writing any of it up, I reran the identical commands a few minutes later. Same code, same build, same machine.

| Metric | Java | Rust |
|---|---|---|
| Avg game duration | 1.854s | 2.385s |
| p95 game duration | 6.404s | 8.94s |
| Max game duration | 8.5s | 9.705s |

What I got the second time: Java *ahead* on every latency metric. Nothing about the code had changed between the two runs, so something else had.

### Solution

`uptime` pointed at the likely culprit: a load average of 29–45 on an 8-core laptop, with background endpoint security and DLP scanning competing for CPU with everything else running on the box. I only checked after the runs, so I can't prove the load caused the difference, but triple-to-quintuple oversubscription is a pretty strong suspect, and it didn't hit both implementations equally. Java's average game time swung by more than 3x between the two runs, while Rust's moved by about 15%. That fits how the Java engine works: it invokes each bot's `makeMoves()` in parallel using a `CompletableFuture` per bot per phase, a thread-pool-heavy pattern that is a plausible victim when the scheduler is fighting over 8 cores.

The fix wasn't a cleverer measurement, just a more disciplined one: close everything non-essential, and run each implementation three times rather than once. A single timed run on a shared machine can't distinguish a real architectural difference from whatever else was happening on the box at that moment, and it's tempting to stop as soon as the first number looks like the answer you wanted.

---

## 2. What Survived the Noise: Memory and a Bug

### Problem

Once I'd run three trials per implementation on a quieter machine, the throughput numbers settled, but into something far less exciting than either of the first two runs:

| Metric | Java (median of 3) | Rust (median of 3) |
|---|---|---|
| Avg game duration | 1.785s | 1.872s |
| p95 game duration | 6.404s | 7.683s |
| Max game duration | 8.5s | 8.585s |

Every one of those numbers is within a few hundred milliseconds of its counterpart, well inside the trial-to-trial variance I was still seeing even with the noisy neighbours closed. The honest conclusion: there's no meaningful throughput difference between the two implementations for this workload. If I'd published either of the first two runs, I'd have published a confident but wrong answer.

### Solution

Rather than trust any single metric, I looked for what stayed constant regardless of which run or which day I measured on. Two things did.

The first was memory, measured across every run on two different days under two very different load conditions:

| Metric | Java (median of 3) | Rust (median of 3) |
|---|---|---|
| Baseline RSS (idle) | 308.1 MB | 30.0 MB |
| Avg RSS under load | 1547.9 MB | 290.4 MB |
| Peak RSS under load | 1726.0 MB | 328.7 MB |

The absolute numbers moved around (Java's idle footprint ranged from 92 MB to 334 MB across runs), but the ratio didn't: Rust used roughly 4.5–11x less memory at idle and 4–5.5x less under load, in every run. Unlike timing, this is a property of the runtime, not the environment.

*[RSS]: Resident Set Size — the physical memory a process actually has mapped in RAM

The second was correctness, though not in the way I first reported. The benchmark counts disqualifications, where a bot is removed for trying to move a player it doesn't own. My first tally said Java had thousands of them. It turned out Java reports every disqualified bot again in each later phase, and I'd been adding up the repeats: a single disqualified bot in a 486-phase game was counted 470 times. Counted properly, roughly one in four Java games loses a bot this way (12–14 games out of every 50). Rust enforces the same rule and recorded none. That's not a performance story, it's a real bug in how the Java engine or its default bots handle player ownership, one that shows up regardless of load, and that the Rust rewrite doesn't reproduce.

That bug was something that had been apparent when using the Java implementation in real situations, but nobody had ever had the time to investigate it fully. The Rust version doesn't exhibit it, without it ever being deliberately targeted.

---

## 3. A Fixed Gap, or a Leak Waiting to Happen?

### Problem

A 5x memory gap is a good headline, but 50 games finishing in under a minute isn't long enough to tell you whether that gap is a fixed architectural cost or the early slope of something that keeps climbing the longer the server stays up. Those look identical on a short run and mean very different things for a server you'd actually want to deploy.

### Solution

I reran both implementations at four times the scale, 200 games instead of 50, and looked at the full RSS time series rather than just the average and peak:

| Metric | 50 games | 200 games |
|---|---|---|
| Java avg RSS under load | 1547.9 MB | 1643.1 MB |
| Java peak RSS under load | 1726.0 MB | 1813.6 MB |
| Rust avg RSS under load | 290.4 MB | 400.0 MB |
| Rust peak RSS under load | 328.7 MB | 450.0 MB |

Both implementations show the same shape when you look at the time series in 10 segments rather than a single average: a ramp-up over the first fifth or so of the run, then a plateau for everything after, with a sawtooth (garbage collection on the Java side) rather than a sustained climb. Java's memory barely moved for 4x the games, a 5-6% increase, which argues against the gap being caused by something that accumulates per game. Rust grew a bit more in relative terms (37-38%) but still levelled off well before the run ended, and stayed at around a quarter of Java's footprint throughout.

Reassuringly, the disqualification rate held steady at scale too: about a quarter of Java games (50 of 200), and still none for Rust.

---

## Summary

My first benchmark run said Rust was three times faster. My second, minutes later, said the opposite. Neither was a reliable statement about the two implementations; both were statements about what else my laptop was doing at the time. Three trials on a quieter machine showed the throughput difference, the number I'd actually set out to measure, mostly isn't there.

What was there, reproducibly, regardless of system noise or scale: Rust uses a fraction of the memory, that gap is a fixed cost rather than a leak that worsens over time, and the migration appears to have fixed a real correctness bug in the Java original without anyone setting out to fix it. None of those was the headline I expected going in, which is exactly why it's worth saying: when you're benchmarking a migration, don't trust a single run, don't assume the metric you expected to move is the one that actually will, and don't assume a gap you've measured at one scale still means the same thing at another. The same discipline that AI-assisted migration needs elsewhere, verifying rather than trusting the first plausible-looking output, applies just as much to measuring the result afterwards.
