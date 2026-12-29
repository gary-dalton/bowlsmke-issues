---
title: "Tournament Admin Guide — 2026"
description: "Operational guide for club admins — tournament templates, ticket types, and creating tournaments from templates."
created: 2026-03-16
updated: 2026-12-29
---

# Tournament Admin Guide — 2026

**For the 2026 season. Last updated December 29, 2026.**

This guide covers how to set up tournament templates and create tournaments from them. For day-of operations (participants, teams, cash handling), see the [Tournament Director Guide](tournament-director-guide.md).

You need tournament admin access for everything here. Tournament Directors can see the tournament list and open the Builder, but cannot create or edit tournaments, tickets, or templates.

---

## 1. Templates

A template is a reusable blueprint that defines how a tournament works. Every tournament must reference a template.

### Creating / Editing a Template

Go to **Admin → Tournaments** and open the **Manage Templates** tab. Click **Add New Template**, or **Copy** / **Edit** on an existing one.

| Field | What it controls |
|-------|-----------------|
| **Template Name / Description** | Carried to new tournaments as defaults |
| **Team Size** | Players per team (1 = singles). Also sets the team ticket price |
| **Tournament Bracket** | Optional bracket structure |
| **Status** | Available, Unavailable, or Draft |
| **Ruleset Type** | Rule family — see below |
| **Event Type (legacy)** | Being phased out. Use Teammate Filters to control who can be paired |

### Structural Flags

These describe the event and appear in the Template Summary. They do not make the system do anything: turning on Random Team Assignment, for example, does not draw teams for you.

- **Constant Team Size** — every team has the same number of players
- **Sub-teams Allowed** — a team may be split into smaller groups
- **Fixed Team Assignment** — teams are set in advance
- **Random Team Assignment** — teams are drawn at random
- **Seeded Teams** — teams are seeded

### Rulesets

- **Generic Event** — use this for every tournament except a ladder, including blind draws and selected sides
- **Blind Draw** and **Selected Sides** — currently offer the same options as Generic Event and behave the same way
- **Ladder Challenge** — ongoing ladder competitions with challenge/response mechanics

### Generic / Blind Draw / Selected Sides Options

- **Ticket Types (SKU Roles)** and **Capacity Pooling** — see section 2
- **Gender Restriction** — **Any** (default), **Men's Only**, or **Women's Only**
- **Payment Gateways** — the payment methods put on generated tickets. The default is all of them, but we usually select only **cash**.
- **Teammate Filters** — who can be paired on a team: **Opposite Gender** (mixed pairs) or **Veteran/Novice**. They limit the names offered to both the team leader and the Tournament Director.

### Ladder Templates

Ladder templates have their own settings (challenge range, response windows, inactivity rules, vacation holds, notifications). For how these work for players, see the [2026 Ladder Challenge handout](https://werkspc.com/groups/lawn-bowls/ladder-challenge/). If you change a ladder setting, check that the handout still matches.

---

## 2. Ticket Types (SKU Roles)

Each template defines which ticket types it offers via the **Ticket Types (SKU Roles)** checkboxes. These decide which tickets are generated for the tournament and at what price.

Most tournaments only need **Individual** and **Team** entries. The generated price is the tournament's price times the multiplier:

| Ticket type | Spots used | Price multiplier | Notes |
|------|-------|-----------|-------|
| Individual Entry | 1 | 1 | One person |
| Team Entry | team size | team size | Registers the whole team in one purchase |
| Full Day | 1 | 1 ÷ number of days | Full price for a one-day tournament |
| Morning / Afternoon Session | 1 | 0.5 | Half-day entry |
| Day 1, Day 2, … | 1 | 1 ÷ number of days | Not a checkbox: created automatically when the tournament lasts 2 to 10 days |

**Capacity Pooling:** By default, all ticket types share the tournament's total capacity, so selling one reduces what is left of the others. Uncheck a type to give it its own separate count. For example, a blind draw might have 10 morning and 10 afternoon places instead of 20 shared. A separate count starts at one tenth of total capacity, so set the quantity you want after generating the tickets.

Look at the existing templates for examples.

---

## 3. Creating a Tournament from a Template

Go to **Admin → Tournaments**, **Manage Tournaments** tab. Either:

- Click **Create New Tournament** and pick the template. This fills in the name, description, format, team sizes, and bracket.
- Click **Copy** on an existing tournament. The copy starts as a Draft with its dates moved forward one year. Check the dates, and enter a new SKU suffix.

A **Template Summary** appears so you can verify the template before saving.

Then:

1. Set the **dates**, **registration dates**, **location**, **contact**, **price**, **Team Slots**, and **status**. Capacity is worked out from the team slots and team size.
2. Turn on **Uses Ticketing System?** if people will register with tickets. Leave it off for free events such as the ladder.
3. Save.
4. In the tournament list, click **Tickets**, then **Generate Tickets**. Ticket types that already exist are skipped.
5. Check each ticket's price and quantity, and delete any you don't need.

Set the price, dates, and team slots before generating. Changing them afterward does not update tickets that already exist.
