# Install and use Career Cockpit

You need an Airtable account. No code is required. The sample data is invented, so you can explore first and replace it later.

## Part 1. Install

### 1. Copy the base

1. Open the [demo base](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN) and click **Copy base** at the top.
2. Sign in to Airtable if asked, choose your workspace and click **Add base**.
3. In your copy, open **Interfaces**. The three pages are ready: Aujourd'hui (Today), Parcours des candidatures (application pipeline) and Parcours LinkedIn (LinkedIn pipeline).

Your copy is separate from the demo. What you enter stays in your own workspace.

### 2. Turn on today's date

The demo treats 22 December 2026 as today, so that its alerts match the screenshots. Before you use your copy, edit these two formula fields and replace each `DATETIME_PARSE("2026-12-22","YYYY-MM-DD")` with `TODAY()`:

- **Offres**, field **Alerte suivi**: two places.
- **Approches LinkedIn**, field **À faire**: one place.

### 3. Optional automations

I use these three in my working bases. Create them in **Automations**, then turn them on.

| Automation | Trigger | Action |
| --- | --- | --- |
| Date the application | Offres record matches: Statut is Postulé and Postulé le is empty | Update the record: Postulé le = today's date |
| Close after four weeks | Every day: find Offres where Statut is Postulé and Postulé le is 28 days ago or more | For each one, Statut = Sans réponse (clos) |
| Archive closed roles | Offres record matches: Statut is Refus, Sans réponse (clos) or Écartée, and Archivée is unchecked | Archivée = checked |

## Part 2. Use it every day

**When you find a role**
1. Add the company to Sociétés ciblées if it is new.
2. Add the role to Offres with its link, a score out of 100 and the stage **À qualifier**.
3. Write a next action and its date. Without one, the alert appears.

**When you apply**
1. Move the card to **Postulé** and fill in **Postulé le**, unless the automation does it.
2. Update the next action. The follow-up date is calculated for you.

**When you contact someone**
1. Add the person to Approches LinkedIn and link their company.
2. Move the card after each step. When you send the first message, set **Relance prévue le**.

**Each morning**
1. Open **Aujourd'hui** and clear the alerts.
2. After an application follow-up, fill in **Relancé le**. After a LinkedIn follow-up, move the contact to **Relancé**.

**Each week**
1. Add one row to Bilan hebdo with your figures, what worked and one change to try.
2. If the change becomes a rule, add it to Paramètres.

**When you are ready for real data,** delete the sample rows and keep the fields. Write your own criteria in Paramètres.

## Working with an AI assistant

The base works without one. To add one, connect Airtable to Claude or ChatGPT, give it access to this base only, and ask it to read Paramètres before it adds a role or drafts a message. Review every draft and send it yourself. My own scheduled research is not part of this package.

## Build it yourself

To rebuild the base from the CSV files, follow the [manual steps](examples/README.md).

## What was tested

On 22 December 2026, by Claude, on the French version of Airtable in Chrome.

**Tested**
- The copy link. The five tables, the sample rows, the formulas and the three pages arrived in the copy, and the Today page shows the same figures as the demo. The copy was made from the account that owns the demo.
- The formulas with `TODAY()`, in a separate test base.

**Not tested**
- Copying from another Airtable account.
- The optional automations. They are described from my working bases and are not in the demo.
- Other languages, browsers and Airtable plans.
