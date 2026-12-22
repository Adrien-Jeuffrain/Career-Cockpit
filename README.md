# Career Cockpit

An Airtable workspace that runs a job search from the first look at a role to the final answer. It connects three things I was tracking separately: job openings, LinkedIn outreach and application materials.

**Everything shown here is invented.** Companies, people, dates and messages come from a demo base built for this page. My real data stays private.

> **En français.** Career Cockpit est un outil Airtable qui pilote une recherche d'emploi, de l'offre repérée à la réponse finale.
> - **Offres** : 9 étapes, un score d'intérêt et une prochaine action pour chaque offre.
> - **LinkedIn** : invitations, messages et relances, reliés aux sociétés ciblées.
> - **Alertes** : action en retard, relance due, offre sans prochaine action.
> - **IA** : elle recherche et prépare les textes. Je relis, je corrige et j'envoie.
> - **Bilan** : les chiffres de la semaine et ce qu'il faut ajuster.
>
> **[Voir la démo et la copier dans votre compte Airtable](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN)**

## What it looks like

The interface is in French because I use it in French. See the [glossary](#glossary).

**Today.** Open applications, roles to review and everything that needs attention.

![Dashboard with three counters and the list of applications with their stage and alert](assets/today-applications.png)

![LinkedIn messages and follow-ups to send today](assets/today-linkedin.png)

**Application pipeline.** At least one example at each of the nine stages.

![Application board from To review to Dismissed](assets/applications-pipeline.png)

**LinkedIn pipeline.** From the invitation to the reply. Each contact shows whether I have already applied to their company.

![LinkedIn board from To invite to Follow-up sent](assets/linkedin-pipeline.png)

## How a role moves through it

1. **Spotted.** A role arrives with its link and fit score. With no next action, it raises an alert.
2. **Prepared.** A tailored CV is drafted from my reference CV, then I edit it. Its file name is kept with the role.
3. **Applied.** A follow-up date is set 14 working days later.
4. **Contacted.** People at the same company are linked, so an application and a conversation can move together.
5. **Followed up.** When a date is reached, the role or contact appears on the Today page.
6. **Closed.** Offer, hire, rejection, or no reply after four weeks.

In my working bases, Airtable automations date an application when it is marked as sent, close it after four weeks without a reply and archive closed roles. The demo base leaves these automations out.

## Structure

| Table | Purpose | Linked to |
| --- | --- | --- |
| Offres | Role, stage, score, next action, follow-up and CV | Sociétés ciblées |
| Approches LinkedIn | Contact, stage, dates and drafts | Sociétés ciblées |
| Sociétés ciblées | Product, size, news and reason for interest | Offres, Approches LinkedIn |
| Bilan hebdo | Weekly applications, replies, interviews and acceptance rate | |
| Paramètres | Search criteria and writing rules the assistants read | |

Target companies sit in the middle. This is what lets a contact show “already applied” without typing it twice. My working bases also hold a reference CV, the only source of facts for tailored documents.

## Who does what

- **Claude**, through an agent called Wendy, runs scheduled research and adds roles, companies and contacts.
- **ChatGPT** drafts messages, CVs and cover letters from my reference CV and the rules in the base.
- **I** set the criteria, choose where to apply, edit the drafts and send everything.

I designed the workflow and its rules. I built the base and wrote this page with help from both assistants.

## Results and limits

I have used it since December 2026 for two searches: AI and tech sales, and creative direction and marketing. I obtained **2 interviews in under three weeks**.

- **What works.** Every open role has a visible next step, and follow-ups no longer depend on memory.
- **What I can't claim.** I have no comparison without the tool, so I can't say how much of the result comes from it.
- **What still needs a person.** Fit scores and drafts can be wrong. Nothing is sent without my review.
- **What takes effort.** The base is only useful if stages are updated after each action.

## Install and use it

**[Open the demo base](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN)** to explore it, or click **Copy base** there to get your own copy with its three pages. The [guide](GUIDE.md) covers setup and daily use.

## Glossary

| French | English |
| --- | --- |
| Offres, Approches LinkedIn, Sociétés ciblées | Roles, LinkedIn outreach, Target companies |
| Bilan hebdo, Paramètres | Weekly review, Settings |
| Société or Entreprise, Poste, Statut | Company, Role, Stage |
| Prochaine action, Date prochaine action | Next action, Next action date |
| Postulé le, Relance prévue le, Relancé le | Applied on, Follow-up due on, Followed up on |
| Alerte suivi, À faire | Follow-up alert, To do |
| Sans prochaine action, Action en retard, Relance due | No next action, Action overdue, Follow-up due |
| J'ai postulé ici | I have applied here |

**Application stages:** À qualifier (to review), À postuler (to apply), Postulé (applied), Entretien en cours (interviewing), Proposition (offer), Embauché (hired), Refus (rejected), Sans réponse (clos) (closed, no reply), Écartée (dismissed).

**LinkedIn stages:** À inviter (to invite), Invité (invited), Connecté (connected), Message envoyé (message sent), Réponse (replied), Relancé (follow-up sent), Clos (closed).
