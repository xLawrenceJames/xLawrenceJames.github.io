---
title: "Blueprint Analyst: a SOC training range I'm building"
category: Side project
order: 1
summary: A browser-based practice environment that mimics a real analyst portal, with realistic incidents and a working KQL engine. Built because I remember how hard it was to learn investigation properly.
live_url: https://blueprintanalyst.com
tools: [JavaScript, Supabase, Postgres, Row-level security, AWS Amplify, Route 53]
---

## The problem

When I started as an analyst, the hard part wasn't knowing what a process tree is. It was knowing what questions to ask, in what order, and when you've got enough to make a call. Most training gives you the answer before you've had a chance to get it wrong. I wanted something closer to a real shift.

## What it is

[Blueprint Analyst](https://blueprintanalyst.com) is a browser-based range that looks and behaves like an XDR analyst portal: an incident queue, alert stories with process trees, device timelines, an action centre and a working KQL engine over the scenario's logs. You investigate a realistic incident end to end and have to classify it before you can close it, just like the real thing.

- **Scenarios are data**: logs for each table, alerts and incidents, a brief, and a separate answer key. Three levels, from invoice-lure phishing with an infostealer up to AiTM, OAuth consent abuse, password spray and ransomware staging.
- **Two modes**: guided, with hints and checkpoints, and real-world, with nothing.
- **Dynamic time**: every scenario is re-based to the current date, so the logs look like they happened this morning.

## Security decisions

It's a security training product, so it has to be built properly.

- **No home-made login.** Managed auth from day one, with email verification, password reset and MFA.
- **Row-level security on by default**, so users can never read each other's data.
- **Answers checked server-side.** Scenarios live in the database split into player data and the answer key, and answers are checked by server functions. You can't read the answers out of the browser.
- **Only the public key in the front end.** The service key never leaves the server side.
- **MFA on every account in the chain**: source control, cloud hosting and the database. Signing in to the database with source control makes source control the key to both, so its MFA is non-negotiable.
- **Budget alerts** at 50, 75 and 90% of a small monthly cap.

## What I learned

Cloud account basics (root versus IAM users, billing alarms), DNS and domain registration, auth flows and redirect URLs, row-level security, CI/CD from a Git branch, and a lot about product thinking. One lesson that stuck: scenario notes leaked hints into real-world mode. Hints now live only in guided content, which is the same principle as keeping secrets out of the front end.
