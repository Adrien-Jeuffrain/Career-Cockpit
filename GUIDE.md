# Install and use Career Cockpit

You need an Airtable account. No code is required. The sample data is invented, so you can explore first and replace it later.

## Part 1. Install

### 1. Copy the base

1. Open the [demo base](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN) and click **Copy base** at the top.
2. Sign in to Airtable if asked, choose your workspace and click **Add base**.
3. In your copy, open **Interfaces**, then click **Publish** and confirm. This makes the three pages available in your own workspace only: Aujourd'hui (Today), Parcours des candidatures (application pipeline) and Parcours LinkedIn (LinkedIn pipeline).

Your copy is separate from the demo. What you enter stays in your own workspace.

### 2. Turn on today's date

The demo treats 22 December 2026 as today, so that its alerts match the screenshots. Before you use your copy, edit these two formula fields and replace each `DATETIME_PARSE("2026-12-22","YYYY-MM-DD")` with `TODAY()`:

- **Offres**, field **Alerte suivi**: two places.
- **Approches LinkedIn**, field **À faire**: one place.

The Today page also shows a line saying that the data is fictional. Edit or delete it when you add your own.

### 3. Optional automations

I set up these three in my working bases. Create them in **Automations**, then turn them on. Airtable plans limit the number of runs per month. When I reach that limit, ChatGPT applies the same rules on request.

| Automation | Trigger | Action |
| --- | --- | --- |
| Date the application | Offres record matches: Statut is Postulé and Postulé le is empty | Update the record: Postulé le = today's date |
| Close after four weeks | Every day: find Offres where Statut is Postulé and Postulé le is 28 days ago or more | For each one, Statut = Sans réponse (clos) |
| Archive closed roles | Offres record matches: Statut is Refus, Sans réponse (clos) or Écartée, and Archivée is unchecked | Archivée = checked |

## Part 2. Set up your search

Explore the samples first. When you are ready, delete the rows in Offres, Approches LinkedIn, Sociétés ciblées and Bilan hebdo. In Paramètres and Mon CV, keep the rows and replace their content.

### 1. Set your targeting

Open **Paramètres** and replace each example with your own rule. This is what you, or your assistant, read before adding anything.

| Row in Paramètres | What it decides |
| --- | --- |
| Secteur, Taille des sociétés | Which companies enter Sociétés ciblées |
| Postes recherchés, Zone et mode de travail, À écarter | Which roles enter Offres, and which are dismissed |
| Qui contacter | Which people to look for on LinkedIn, and in what order |
| Contacts par société, Ordre des sociétés | How many people per company, and which companies come first |
| Invitations par semaine, Candidatures par semaine | Your weekly pace |
| Délai avant relance, Délai avant relance LinkedIn | When to follow up |
| Ton des messages, Source des faits | How drafts are written |
| Qui prépare les candidatures, Introduction du CV, Lettre de motivation | When a tailored CV is requested, who does what, and how the introduction and the letter are written |

A rule applies when its **Statut** is Validé. Leave it on À valider while you are still deciding. These rows guide you and the assistant. They do not change the formulas: the 14 working days after an application are set in the **Relance prévue le** formula in Offres.

### 2. Choose companies, then people

1. In **Sociétés ciblées**, add a company that fits your rules. Fill in its product, size and recent news.
2. Set **Angle**, your reason for being interested: Produit (product), Valeurs (values) or Évolution (growth). It gives your messages a starting point.
3. In LinkedIn, open the company page, then its people. Search for the job titles in **Qui contacter**, for example “recruitment”, “sales director” or “CEO”.
4. Add each person to **Approches LinkedIn**. Set **Rôle** to Recrutement, RH, Futur manager, CEO, Fondateur or Pair (peer), and link the company.

### 3. Add your CV

In **Mon CV**, replace the sample text with the full text of your own CV, with real dates and figures. One version is enough. Add a second if you apply for two kinds of role. Anything missing from this text cannot appear in your drafts.

### How the tables are linked

```mermaid
flowchart LR
  P["Paramètres<br/>targeting and rules"] -.->|"decides who enters"| S["Sociétés ciblées<br/>companies"]
  S ---|"Société"| O["Offres<br/>roles"]
  S ---|"Société"| L["Approches LinkedIn<br/>people"]
  C["Mon CV<br/>reference CVs"] ---|"CV de référence"| O
```

You make three links, by choosing a row in the field: **Société** in Offres, **Société** in Approches LinkedIn, and **CV de référence** in Offres. Airtable does the rest. As soon as a role has a date in **Postulé le**, its company shows ✅ Postulé, and so does every contact at that company.

### One company through every table

Follow **Exemple Robotique** in the demo:

1. **Paramètres** asks for companies with AI at the core of their product and 20 to 200 people.
2. **Sociétés ciblées**: Exemple Robotique makes AI-driven robotic arms and has 80 people. It fits. The angle is Produit.
3. **Offres**: two roles are linked to it. Responsable grands comptes was sent on 5 December and is at the interview stage. Business Developer, scored 90, is ready to send.
4. **Mon CV**: the first role uses CV Grands comptes, the second uses CV Prospection. Each introduction only uses facts from its own CV.
5. **Approches LinkedIn**: Eden (recruitment) has replied, Alix (future manager) has just connected, and Ange is a peer. All three show ✅ Postulé, because of the role sent on 5 December.
6. **Aujourd'hui**: the page asks you to send Alix their message. The Business Developer application is due on 22 December.

## Part 3. Tailor a CV with ChatGPT

Airtable shows which roles need documents and stores the result. ChatGPT writes the text. Airtable writes nothing by itself.

### 1. Connect ChatGPT, once

1. In ChatGPT, open **Settings**, then **Apps**, and install **Airtable**.
2. Choose which base it can access. Select only your copy of Career Cockpit.

Airtable says the app works on [all ChatGPT and Airtable plans](https://airtable.com/chatgpt). Claude can do the same work with its own Airtable connector and the same prompt.

### 2. Prepare the role

1. Put the role in **À qualifier**, with its link, its **Société** and its **CV de référence**. **Documents à produire** shows **À produire**.
2. Many job sites block assistants. If yours does, paste the main tasks from the ad into **Pourquoi / vigilance**.

### 3. Paste the prompt

Start a chat, select Airtable, and paste this. Replace the base name in the first line. The prompt is in French because the base is.

```text
Travaille dans ma base Airtable « NOM DE MA BASE ».

1. Lis la table Paramètres. Applique seulement les règles au statut Validé.
2. Dans la table Offres, prends les lignes où « Documents à produire » indique « À produire » et où « Intro CV personnalisée » est vide.
3. Pour chaque offre, lis l'annonce (champ Lien), le champ « Pourquoi / vigilance », la société liée et le texte complet du CV de référence lié.
4. S'il manque les missions du poste ou le CV de référence, n'écris ni introduction ni lettre. Écris « À compléter : » et l'information manquante dans « Suivi des documents », puis passe à l'offre suivante.
5. Sinon, remplis ces trois champs :
   - « Intro CV personnalisée » : applique la règle « Introduction du CV » de Paramètres. 3 ou 4 phrases naturelles, à la première personne, 600 caractères au maximum. Mets en avant une ou deux expériences qui font écho au produit ou aux clients de la société, avec un exemple concret relié au poste. Tourne la dernière phrase vers la société.
   - « Lettre de motivation » : applique la règle « Lettre de motivation » de Paramètres. 200 mots au maximum. Objet avec le poste, « Madame, Monsieur, », puis trois courts paragraphes : une expérience du CV proche du poste, avec ses chiffres ; ce qu'elle apporte au poste et à la société ; une proposition d'échange. Termine par « Cordialement, » et le nom du CV.
   - « Suivi des documents » : « À relire : introduction et lettre », puis les faits du CV que tu as utilisés.
6. Utilise uniquement les faits et les chiffres du CV lié, sans les arrondir ni les embellir. Si le poste demande une compétence absente du CV, ou si l'annonce est incomplète, signale-le dans « Suivi des documents », jamais dans la lettre. Ne parle pas de salaire.
7. Ne modifie aucun autre champ. Ne change pas le statut, n'inscris pas de nom de fichier et n'envoie rien.
8. Termine par une courte liste : les offres traitées, et celles à compléter avec la raison.
```

The trigger, the introduction rules and the way missing information is reported are the ones in my own bases, reworded without private details. My bases hold no written rule for letters, so this one was deduced from the structure of the letters they contain. No sentence was copied. Keeping missing information out of the letter was added for this package.

To change how the introduction or the letter is written, edit **Introduction du CV** or **Lettre de motivation** in Paramètres and the matching line in the prompt.

### 4. Review and finish

1. Read the introduction and the letter. Check every fact against your CV, and edit the text.
2. Paste the introduction at the top of your own CV, in Word, Canva or any other tool, and export it as a PDF.
3. Save it in one folder, for example **CV personnalisés**, with your name and the company: `Prénom Nom Exemple Robotique.pdf`. For a second role at the same company, add the job.
4. Enter that same name in **CV personnalisé — fichier**. **À produire** disappears.
5. Move the role to **À postuler**, then send the application yourself.

**Try it with the samples.** In a fresh copy, two roles show À produire. Exemple Data has its tasks filled in, so it should receive an introduction and a letter. Exemple Logistique has none, so it should stay marked “À compléter”.

**Run it every day.** ChatGPT offers [scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt). You can use the same prompt there, if your plan lets a task write to Airtable without asking you. Roles that already have an introduction are skipped, so running it twice creates no duplicates.

## Part 4. Use it every day

**When you find a role**
1. Add the company to Sociétés ciblées if it is new.
2. Add the role to Offres with its link, a score out of 100 and the stage **À qualifier**.
3. Link its company in **Société** and choose its **CV de référence**.
4. Write a next action and its date. Without one, the alert appears.
5. Tailor the CV with [part 3](#part-3-tailor-a-cv-with-chatgpt), then move the role to **À postuler**.

**When you apply**
1. Move the card to **Postulé** and fill in **Postulé le**, unless the automation does it.
2. Update the next action. The follow-up date is calculated for you.
3. Move the PDF to a folder for sent CVs, so you know which version each company received.

**When you contact someone**
1. Add the person to Approches LinkedIn and link their company.
2. Move the card after each step. When you send the first message, set **Relance prévue le**.

**Each morning**
1. Open **Aujourd'hui** and clear the alerts.
2. After an application follow-up, fill in **Relancé le**. After a LinkedIn follow-up, move the contact to **Relancé**.

**Each week**
1. Add one row to Bilan hebdo with your figures, what worked and one change to try.
2. If the change becomes a rule, add it to Paramètres.

## Working with an AI assistant

The base works without one. The assistant that tailors CVs can also draft LinkedIn messages: give it access to this base only, and ask it to read Paramètres and Mon CV first. Review every draft and send it yourself. My own scheduled research is not part of this package.

## Build it yourself

To rebuild the base from the CSV files, follow the [manual steps](examples/README.md).

## What was tested

On 22 December 2026, by Claude, on the French version of Airtable in Chrome.

**Tested**
- The copy link. The six tables, the sample rows, the links, the formulas and the three pages arrived in the copy. The copy was made from the account that owns the demo. Publishing the pages took one click and one confirmation.
- The two formulas changed to `TODAY()` in that copy.
- A new company, role and contact, followed from “À produire” to the follow-up alert. The role left the document queue once its file name was entered, the contact showed ✅ Postulé, and the Today page updated its figures. The records and formulas were changed through the Airtable connector.
- The steps of the CV prompt, followed by Claude through its Airtable connector. Exemple Data received an introduction and a letter using only facts from the linked CV. Exemple Logistique was marked “À compléter”.

**Not tested**
- Copying from another Airtable account.
- This version of the prompt inside ChatGPT, and as a ChatGPT scheduled task.
- The optional automations. They are described from my working bases and are not in the demo.
- Other languages, browsers and Airtable plans.
