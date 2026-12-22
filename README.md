# Career Cockpit

![Career Cockpit, an Airtable workspace to track applications, outreach and follow-ups](assets/career-cockpit-cover.png)

*Simplified illustration in English. The real screens are in French, and shown [below](#what-it-looks-like).*

**Your whole job search in one place.** Roles, applications, LinkedIn contacts, CVs and follow-ups are often scattered. Career Cockpit connects them in Airtable and shows you each day what to do first.

- **Roles come to you.** Your job alerts from LinkedIn and other sites arrive by email. Once connected to your mailbox, the assistant adds the ones that fit your criteria to Airtable and checks for duplicates.
- **You know what to do today.** One page brings together the roles to review, the follow-ups to send and the overdue actions.
- **You follow every application.** From the first look at a role to the final answer, each stage is visible, with the next action and its date.
- **You contact the right people.** Recruiter, HR, future manager or CEO: each contact is linked to their company, and you see whether you have already applied there.
- **You tailor each application.** Once connected, ChatGPT or Claude drafts the CV introduction and the letter from your CV and the job ad. As an option, it can also reword the content of your CV for the role, without inventing anything. You review, then you send.
- **You improve every week.** A weekly review brings together your figures, what worked and what to change.

**Everything shown here is invented.** Companies, people, dates and messages come from a demo base built for this page. My real data stays private.

> **En français : toute votre recherche d'emploi au même endroit.** Offres, candidatures, contacts LinkedIn, CV et relances sont souvent éparpillés. Career Cockpit les relie dans Airtable et vous montre chaque jour quoi faire en premier.
> - **Les offres viennent à vous.** Vos alertes LinkedIn et celles des autres sites d'emploi arrivent par mail. Une fois connecté à votre messagerie, l'assistant ajoute dans Airtable celles qui correspondent à vos critères et vérifie les doublons.
> - **Vous savez quoi faire aujourd'hui.** Une page rassemble les offres à étudier, les relances à envoyer et les actions en retard.
> - **Vous suivez chaque candidature.** De l'offre repérée à la réponse finale, chaque étape est visible, avec la prochaine action et sa date.
> - **Vous contactez les bonnes personnes.** Recruteur, RH, futur manager ou CEO : chaque contact est relié à sa société, et vous voyez si vous y avez déjà postulé.
> - **Vous adaptez chaque candidature.** Une fois connecté, ChatGPT ou Claude prépare l'introduction du CV et la lettre à partir de votre CV et de l'offre. En option, il peut aussi reformuler le contenu du CV pour le poste, sans rien inventer. Vous relisez, puis vous envoyez.
> - **Vous progressez chaque semaine.** Un bilan hebdomadaire réunit vos chiffres, ce qui a marché et ce qu'il faut changer.
> - **Vous l'adaptez librement.** Quatre étapes pour l'installer, puis vous ajoutez les options, les champs et les tables que vous voulez.
>
> Je l'utilise pour ma propre recherche : 2 entretiens obtenus en moins de 3 semaines.
>
> **[Voir la démo et la copier dans votre compte Airtable](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN)**

## What it looks like

The interface is in French because I use it in French. See the [glossary](#glossary).

**Roles (Offres).** The core of the tool. Each role has its stage, score, next action, alert, reference CV and tailored documents.

![Table of 19 roles with stage, score, next action, alert, reference CV, tailored introduction and CV file](assets/offers-table.png)

**LinkedIn outreach (Approches LinkedIn).** Recruiters, HR, future managers, CEOs and peers, each linked to a target company.

![Table of 22 LinkedIn contacts with job title, role, company, stage, messages and dates](assets/linkedin-table.png)

**My CV (Mon CV).** The reference CVs, and the roles that use each one. They are the only source of facts for the drafts.

![Two invented reference CVs with the roles linked to them, and the full text of one](assets/my-cv.png)

**Today.** Open applications, roles to review and everything that needs attention.

![Dashboard with three counters and the list of applications with their stage and alert](assets/today-applications.png)

![Eight LinkedIn messages and follow-ups to send, four counters and the people to invite](assets/today-linkedin.png)

**Application pipeline.** At least one example at each of the nine stages.

![Application board from To review to Dismissed](assets/applications-pipeline.png)

**LinkedIn pipeline.** From the invitation to the reply. Each contact shows whether I have already applied to their company.

![LinkedIn board from To invite to Follow-up sent](assets/linkedin-pipeline.png)

## A tailored CV for every role

Airtable keeps the queue, ChatGPT writes, and I decide.

| Step | Who | What happens |
| --- | --- | --- |
| 1 | Airtable | A role in À qualifier with no CV file shows **À produire** (to produce). |
| 2 | ChatGPT | It reads the ad, the linked company, the linked reference CV and the writing rules. |
| 3 | ChatGPT | It writes a short CV introduction and a cover letter into the role. If something is missing, it says what. |
| 4 | Me | I check every fact, edit the text and export the CV as a PDF. |
| 5 | Airtable | Once the PDF name is entered, the role leaves the queue. |

The rule that matters: **only facts from the reference CV, never an invented one.** In this example, the “12 new clients” in the introduction come from the CV shown above.

![A role with its tailored introduction, linked reference CV, cover letter and document status](assets/tailored-cv.png)

One PDF per role, named after the candidate and the company. The same name goes into Airtable, so each role points to the CV that was sent.

![Folder named CV personnalisés with 14 PDFs, one per role](assets/tailored-cv-folder.png)

*Illustration made for this page, with the invented names of the demo. It is not a screenshot of my files.*

My setup writes the introduction and the letter. Rewording the rest of the CV for the role is an extra, with its own short prompt in the guide.

The [guide](GUIDE.md#option-c-tailor-a-cv-with-chatgpt) has the prompt to paste and the steps to reproduce it. In my own setup, a scheduled program on my Mac also places the introduction in my CV layout and saves the PDF. It is tied to my files, so it is not included. Here, you paste the introduction into your own CV.

## How a role moves through it

1. **Spotted.** Job alerts from LinkedIn, Indeed and other sites arrive by email. The assistant reads them, compares each role with my criteria, and adds it with its link and fit score. With no next action, a role raises an alert. The quality of the list depends on [how the alerts are set](GUIDE.md#option-a-roles-from-your-email-alerts).
2. **Prepared.** A tailored introduction and letter are drafted from the reference CV, then I edit them. The CV file name is kept with the role.
3. **Applied.** A follow-up date is set 14 working days later.
4. **Contacted.** People at the same company are linked, so an application and a conversation can move together.
5. **Followed up.** When a date is reached, the role or contact appears on the Today page.
6. **Closed.** Offer, hire, rejection, or no reply after four weeks.

In my working bases, Airtable automations date an application when it is marked as sent, close it after four weeks without a reply and archive closed roles. When the monthly run limit is reached, ChatGPT applies the same rules by hand. The demo base leaves these automations out.

## Structure

| Table | Purpose | Linked to |
| --- | --- | --- |
| Offres | Role, stage, score, next action, follow-up and tailored documents | Sociétés ciblées, Mon CV |
| Approches LinkedIn | Contact, stage, dates and drafts | Sociétés ciblées |
| Sociétés ciblées | Product, size, news and reason for interest | Offres, Approches LinkedIn |
| Mon CV | Reference CVs, the only source of facts | Offres |
| Bilan hebdo | Weekly applications, replies, interviews and acceptance rate | |
| Paramètres | Targeting: sector, roles, company size, who to contact, who prepares applications, and writing rules | Read by the assistants |

Target companies sit in the middle. This is what lets a contact show “already applied” without typing it twice. The guide explains [how to set your targeting](GUIDE.md#option-b-targeting-and-linkedin) and follows [one company through every table](GUIDE.md#one-company-through-every-table).

My working bases keep one reference CV per search. The demo holds two, to show how a role picks the right one.

## Who does what

- **Claude**, through an agent called Wendy, reads my job alert emails, runs scheduled research, and adds roles, companies and contacts.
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

**[Open the demo base](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN)** to explore it, or click **Copy base** there to get your own copy with its three pages. The [guide](GUIDE.md) takes four steps. Email alerts, targeting, tailored CVs and automations are options you add when you want them, starting with the alerts, and you can extend the base with your own tables, fields and pages.

## Glossary

| French | English |
| --- | --- |
| Offres, Approches LinkedIn, Sociétés ciblées | Roles, LinkedIn outreach, Target companies |
| Mon CV, Bilan hebdo, Paramètres | My CV, Weekly review, Settings |
| Société or Entreprise, Poste, Statut | Company, Role, Stage |
| Prochaine action, Date prochaine action | Next action, Next action date |
| Postulé le, Relance prévue le, Relancé le | Applied on, Follow-up due on, Followed up on |
| Alerte suivi, À faire | Follow-up alert, To do |
| Sans prochaine action, Action en retard, Relance due | No next action, Action overdue, Follow-up due |
| J'ai postulé ici | I have applied here |
| CV de référence, Intro CV personnalisée | Reference CV, Tailored CV introduction |
| Lettre de motivation, CV personnalisé — fichier | Cover letter, Tailored CV file name |
| Documents à produire, Suivi des documents | Documents to produce, Document status |

**Application stages:** À qualifier (to review), À postuler (to apply), Postulé (applied), Entretien en cours (interviewing), Proposition (offer), Embauché (hired), Refus (rejected), Sans réponse (clos) (closed, no reply), Écartée (dismissed).

**LinkedIn stages:** À inviter (to invite), Invité (invited), Connecté (connected), Message envoyé (message sent), Réponse (replied), Relancé (follow-up sent), Clos (closed).
