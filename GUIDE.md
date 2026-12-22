# Install and use Career Cockpit

Four steps to get it running. Then add the options you want, in any order. You need an Airtable account, and no code.

## Install

1. Open the [demo base](https://airtable.com/appVlHhfNEt7aX3hj/shry6weCTUz3QVvnN) and click **Copy base** at the top. Sign in to Airtable if asked.
2. Choose your workspace and click **Add base**. Your copy opens on the **Offres** table (roles).
3. Click **+** at the bottom of the table and add a role you like: company, job title, and **À qualifier** as its **Statut**.
4. Open **Interfaces**, click **Publish** and confirm. **Aujourd'hui** (Today) opens with your role, and an alert asks you for a next action.

**It works.** What you enter stays in your own workspace, separate from the demo. To go back to the tables, click the name at the top left, then **Voir les données** (See data).

The other rows are invented examples. When you no longer need them, delete the rows in Offres, Approches LinkedIn, Sociétés ciblées and Bilan hebdo. Keep the rows in Paramètres and Mon CV, and replace their content.

## Add what you need

| Option | What it adds |
| --- | --- |
| [A. Targeting and LinkedIn](#option-a-targeting-and-linkedin) | Your criteria, your target companies and the people to contact |
| [B. Tailored CVs](#option-b-tailor-a-cv-with-chatgpt) | A CV introduction and a cover letter drafted for each role |
| [C. Automations](#option-c-automations) | Dates and closed roles handled by Airtable |

### Option A. Targeting and LinkedIn

1. In **Paramètres**, replace each example with your own rule.
2. In **Sociétés ciblées**, add a company that fits, and choose your **Angle**: Produit (product), Valeurs (values) or Évolution (growth).
3. On LinkedIn, find the people listed in your **Qui contacter** rule, and add each one to **Approches LinkedIn** with their profile link, **Rôle** and **Société**.
4. In **Offres**, choose the same company in **Société**. Once you have applied, each contact there shows ✅ Postulé.

<details>
<summary>What each rule in Paramètres decides</summary>

This is what you, or your assistant, read before adding anything.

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

</details>

### Option B. Tailor a CV with ChatGPT

Airtable shows which roles need documents and stores the result. ChatGPT writes the text.

1. In **Mon CV**, replace the sample text with the full text of your CV. Anything missing from it cannot appear in your drafts.
2. In ChatGPT, open **Settings**, then **Apps**, and install **Airtable**. Give it access to your copy only.
3. In **Offres**, choose a role in **À qualifier** and fill in its **Lien**, **Société** and **CV de référence**. **Documents à produire** shows **À produire**.
4. Start a chat, select Airtable, and paste the prompt below with the name of your base.
5. Check every fact in the introduction and the letter, paste the introduction into your CV and export it as a PDF.
6. Enter the name of the PDF in **CV personnalisé — fichier**. The role leaves the queue. You send the application yourself.

If the sample roles are still there, the prompt handles them too. It is in French because the base is:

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

<details>
<summary>Tips, daily run and where the rules come from</summary>

- **Job site blocked?** Many job sites block assistants. Paste the main tasks from the ad into **Pourquoi / vigilance**.
- **File names.** Save the PDFs in one folder, for example **CV personnalisés**, with your name and the company: `Prénom Nom Exemple Robotique.pdf`. For a second role at the same company, add the job.
- **Two kinds of role?** Add a second CV to Mon CV.
- **Try it with the samples.** In a fresh copy, two sample roles show À produire. Exemple Data has its tasks filled in, so it should receive an introduction and a letter. Exemple Logistique has none, so it should stay marked “À compléter”.
- **Run it every day.** ChatGPT offers [scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt). You can use the same prompt there, if your plan lets a task write to Airtable without asking you. Roles that already have an introduction are skipped, so running it twice creates no duplicates.
- **Plans.** Airtable says the app works on [all ChatGPT and Airtable plans](https://airtable.com/chatgpt). Claude can do the same work with its own Airtable connector and the same prompt.

The trigger, the introduction rules and the way missing information is reported are the ones in my own bases, reworded without private details. My bases hold no written rule for letters, so this one was deduced from the structure of the letters they contain. No sentence was copied. Keeping missing information out of the letter was added for this package.

To change how the introduction or the letter is written, edit **Introduction du CV** or **Lettre de motivation** in Paramètres and the matching line in the prompt.

</details>

### Option C. Automations

I set up these three in my working bases. Create them in **Automations**, then turn them on. Airtable plans limit the number of runs per month. When I reach that limit, ChatGPT applies the same rules on request.

| Automation | Trigger | Action |
| --- | --- | --- |
| Date the application | Offres record matches: Statut is Postulé and Postulé le is empty | Update the record: Postulé le = today's date |
| Close after four weeks | Every day: find Offres where Statut is Postulé and Postulé le is 28 days ago or more | For each one, Statut = Sans réponse (clos) |
| Archive closed roles | Offres record matches: Statut is Refus, Sans réponse (clos) or Écartée, and Archivée is unchecked | Archivée = checked |

## Make it yours

These options are a starting point. It is your base, so add whatever helps you: a table for events or training, a field for salary or commute time, another page, another automation, a second search with its own CV. You can also ask an AI assistant to build it with you. Only the limits of your Airtable, ChatGPT or Claude plan apply.

Before you rename or delete a field, check whether a formula or the prompt uses it.

## Learn more

### Use it every day

<details>
<summary>When you find a role, apply, contact someone, and each morning and week</summary>

**When you find a role**
1. Add the company to Sociétés ciblées if it is new.
2. Add the role to Offres with its link, a score out of 100 and the stage **À qualifier**.
3. Link its company in **Société** and choose its **CV de référence**.
4. Write a next action and its date. Without one, the alert appears.
5. Tailor the CV with [option B](#option-b-tailor-a-cv-with-chatgpt), then move the role to **À postuler**.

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

</details>

### How the tables are linked

<details>
<summary>Diagram and the three links to make</summary>

```mermaid
flowchart LR
  P["Paramètres<br/>targeting and rules"] -.->|"decides who enters"| S["Sociétés ciblées<br/>companies"]
  S ---|"Société"| O["Offres<br/>roles"]
  S ---|"Société"| L["Approches LinkedIn<br/>people"]
  C["Mon CV<br/>reference CVs"] ---|"CV de référence"| O
```

You make three links, by choosing a row in the field: **Société** in Offres, **Société** in Approches LinkedIn, and **CV de référence** in Offres. Airtable does the rest. As soon as a role has a date in **Postulé le**, its company shows ✅ Postulé, and so does every contact at that company.

</details>

### One company through every table

<details>
<summary>Follow Exemple Robotique from the targeting to the message</summary>

Follow **Exemple Robotique** in the demo:

1. **Paramètres** asks for companies with AI at the core of their product and 20 to 200 people.
2. **Sociétés ciblées**: Exemple Robotique makes AI-driven robotic arms and has 80 people. It fits. The angle is Produit.
3. **Offres**: two roles are linked to it. Responsable grands comptes was sent on 5 December and is at the interview stage. Business Developer, scored 90, is ready to send.
4. **Mon CV**: the first role uses CV Grands comptes, the second uses CV Prospection. Each introduction only uses facts from its own CV.
5. **Approches LinkedIn**: Eden (recruitment) has replied, Alix (future manager) has just connected, and Ange is a peer. All three show ✅ Postulé, because of the role sent on 5 December.
6. **Aujourd'hui**: the page asks you to send Alix their message. The Business Developer application is due on 22 December.

</details>

### Dates in the samples

<details>
<summary>Why the sample alerts do not change</summary>

The sample alerts are calculated as if today were 22 December 2026, so they always match the screenshots. This applies to companies whose name starts with “Exemple ” and to people whose name ends with “ Exemple”. Your own rows use today's date. The counter **Invités cette semaine** always follows the real week.

</details>

### Working with an AI assistant

<details>
<summary>What it can do, and what stays with you</summary>

The base works without one. The assistant that tailors CVs can also draft LinkedIn messages: give it access to this base only, and ask it to read Paramètres and Mon CV first. Review every draft and send it yourself. My own scheduled research is not part of this package.

</details>

### Build it yourself

To rebuild the base from the CSV files, follow the [manual steps](examples/README.md).

### What was tested

<details>
<summary>Tested and not tested</summary>

On 22 December 2026, by Claude, on the French version of Airtable in Chrome.

**Tested**
- The copy link. The six tables, the sample rows, the links, the formulas and the three pages arrived in the copy. The copy was made from the account that owns the demo. Publishing the pages took one click and one confirmation.
- The four installation steps, in a fresh copy, on screen. The role was added after the interface was published, not before. The new role appeared on the Today page with its alert.
- Option A in that copy, from step 2, and the queue of option B, through the Airtable connector. A row of my own used today's date, while the samples kept theirs.
- A new company, role and contact, followed from “À produire” to the follow-up alert. The role left the document queue once its file name was entered, the contact showed ✅ Postulé, and the Today page updated its figures. These records were changed through the Airtable connector.
- The steps of the CV prompt, followed by Claude through its Airtable connector. Exemple Data received an introduction and a letter using only facts from the linked CV. Exemple Logistique was marked “À compléter”.

**Not tested**
- Copying from another Airtable account.
- This version of the prompt inside ChatGPT, and as a ChatGPT scheduled task.
- The optional automations. They are described from my working bases and are not in the demo.
- Other languages, browsers and Airtable plans.

</details>
