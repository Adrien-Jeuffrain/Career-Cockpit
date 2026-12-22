# Build Career Cockpit from the CSV files

Copying the [demo base](../GUIDE.md) is faster. Use these steps to rebuild it yourself.

## 1. Import the six tables

Download the six CSV files from this folder. Create an empty base in Airtable, then import them in this order. For each one, click **+ Add or import**, choose **CSV file**, upload the file, select **Create a new table** and import. Airtable calls it "Imported table", so rename it as shown.

| Order | File | Name the table |
| --- | --- | --- |
| 1 | [societes-ciblees.csv](societes-ciblees.csv) | Sociétés ciblées |
| 2 | [mon-cv.csv](mon-cv.csv) | Mon CV |
| 3 | [offres.csv](offres.csv) | Offres |
| 4 | [approches-linkedin.csv](approches-linkedin.csv) | Approches LinkedIn |
| 5 | [bilan-hebdo.csv](bilan-hebdo.csv) | Bilan hebdo |
| 6 | [parametres.csv](parametres.csv) | Paramètres |

Delete the empty table that came with the new base.

## 2. Set the field types

Airtable guesses the types during the import and gets some wrong. Double-click a column name to change its type, then confirm the warning. The sample values are kept.

| Table | Field | Type |
| --- | --- | --- |
| Offres | Statut, Statut de l'annonce, Source, Responsable | Single select |
| Offres | Score | Number |
| Offres | Lien | URL |
| Approches LinkedIn | Lien du profil | URL |
| Approches LinkedIn | ★ Prioritaire | Checkbox, to add yourself because it is not in the file |
| Offres | Archivée | Checkbox (imported as a select) |
| Offres | Poste | Single line text (imported as a select) |
| Offres | Ajoutée le, Postulé le, Relancé le, Date prochaine action | Date |
| Offres | Pourquoi / vigilance, Intro CV personnalisée, Lettre de motivation, Suivi des documents, Message de relance | Long text |
| Mon CV | Texte du CV | Long text |
| Mon CV | Mis à jour le | Date |
| Approches LinkedIn | Statut, Rôle | Single select (Statut is imported as text) |
| Approches LinkedIn | Invité le, Connecté le, Message envoyé le, Relance prévue le | Date |
| Sociétés ciblées | Angle, Statut | Single select |
| Sociétés ciblées | Taille et stade | Single line text (imported as a multiple select) |
| Bilan hebdo | The six columns of figures | Number |
| Paramètres | Catégorie, Statut | Single select |

In **Approches LinkedIn**, open **Statut** again and drag the options into this order, which the board will follow: À inviter, Invité, Connecté, Message envoyé, Réponse, Relancé, Clos.

## 3. Link the tables

1. In **Offres**, double-click **Société**, open the type list, type `Soci` and choose the link to **Sociétés ciblées**. Save and confirm.
2. In **Approches LinkedIn**, do the same with **Société**.
3. In **Offres**, do the same with **CV de référence**, and choose the link to **Mon CV**.

If Airtable offers to add lookup fields, cancel. You will add the only one you need in the next step.

Airtable matches the names and adds the reverse links. In Sociétés ciblées, rename them **Offres** and **Approches LinkedIn** if needed. In Mon CV, rename it **Offres**.

## 4. Add the calculated fields

Add them in this order, because some depend on earlier ones. Copy names and accents exactly.

**Offres, Relance prévue le.** Formula. Follow-up date, 14 working days after applying.

```
IF(AND({Statut}="Postulé", {Postulé le}, {Relancé le}=BLANK()), WORKDAY({Postulé le}, 14))
```

**Offres, Documents à produire.** Formula. The queue for tailored CVs.

```
IF(AND({Statut}="À qualifier", NOT({Archivée}), {CV personnalisé — fichier}=BLANK()), "À produire")
```

**Offres, Alerte suivi.** Formula. Flags a role with no next action, an overdue action or a follow-up due.

```
IF(OR({Statut}="Postulé", {Statut}="À postuler", {Statut}="À qualifier", {Statut}="Entretien en cours", {Statut}="Proposition"),
  IF({Prochaine action}=BLANK(), "⚠️ Sans prochaine action",
    IF(AND({Date prochaine action}, IS_BEFORE({Date prochaine action}, TODAY())), "⏰ Action en retard",
      IF({Relance prévue le}, IF(IS_AFTER({Relance prévue le}, TODAY()), "", "📩 Relance due"), ""))))
```

**Approches LinkedIn, À faire.** Formula. The next message to send.

```
IF({Statut}="Connecté", "📩 Envoyer le message",
  IF(AND({Statut}="Message envoyé", {Relance prévue le}), IF(IS_AFTER({Relance prévue le}, TODAY()), "", "🔁 Envoyer la relance"), ""))
```

**Approches LinkedIn, Ouvrir LinkedIn.** Button. Label `Ouvrir`, action **Open URL**, with this formula:

```
{Lien du profil}
```

**Sociétés ciblées, J'ai postulé.** Rollup. Linked field **Offres**, field to roll up **Postulé le**, with this formula:

```
IF(LEN(ARRAYJOIN(ARRAYCOMPACT(values), "")) > 0, "✅ Postulé", "")
```

**Approches LinkedIn, J'ai postulé ici.** Lookup. Linked field **Société**, field to look up **J'ai postulé**.

**Bilan hebdo, Taux d'acceptation.** Formula. Share of LinkedIn invitations accepted.

```
IF({Invitations suivies} > 0, ROUND(100 * {Invitations acceptées} / {Invitations suivies}, 0) & " %")
```

The screenshots treat 22 December 2026 as today. The demo base applies that date to the sample rows only. To see the same alerts in your own build, temporarily replace each `TODAY()` with `DATETIME_PARSE("2026-12-22","YYYY-MM-DD")`.

## 5. Build the three pages

Open **Interfaces**, choose to build it yourself, then **Build an interface**. Name it and pick a layout for the first page. Add the other two pages to the same interface.

1. **Aujourd'hui (Today), Dashboard layout.** Show only records where **Archivée** is unchecked.
   - Three numbers from Offres: roles where Statut is Postulé, roles where Statut is À qualifier, and roles where Alerte suivi is not empty.
   - A list of Offres sorted by Date prochaine action, with Entreprise, Poste, Statut, Alerte suivi, Prochaine action, Date prochaine action and Responsable.
   - Messages and follow-ups: a number and a list of Approches LinkedIn where À faire is not empty, with Personne, Ouvrir LinkedIn, Statut, Message envoyé le, Société, À faire, Message après acceptation, Relance, Poste de la personne and J'ai postulé ici.
   - LinkedIn pipeline, four numbers: Statut is À inviter; Invité le is this week; Statut is Invité; Statut is Connecté, Message envoyé or Réponse.
   - Today's invitations: a list of Approches LinkedIn where Statut is À inviter, starred first, with Personne, Ouvrir LinkedIn, Invité le, Statut, Société, Poste de la personne, ★ Prioritaire, Note d'invitation and J'ai postulé ici.
2. **Parcours des candidatures (Application pipeline), Kanban layout.** Source Offres. Change **Stacking field** to Statut, because Airtable may suggest another one.
3. **Parcours LinkedIn (LinkedIn pipeline), Kanban layout.** Source Approches LinkedIn, stacking field Statut.

On both boards, add the fields you want to see on the cards. By default they show only the name.

Click **Publish**.

## 6. Check the result

With the date set to 22 December 2026, you should see:

- **Today:** 3 applications in progress, 2 roles to review, 3 follow-up alerts and 8 LinkedIn messages to send (4 first messages and 4 follow-ups).
- **Alerts:** Exemple Logistique has no next action, Exemple Énergie (Responsable partenariats) is overdue and Exemple Data (Account Manager) needs a follow-up.
- **Documents:** Exemple Data (Business Developer) and Exemple Logistique show À produire.
- **Companies:** every company shows ✅ Postulé except Exemple Logistique.

Put `TODAY()` back in the formulas afterwards.

## What was tested

On 22 December 2026, Claude followed these steps in a new, empty Airtable base, on the French version of Airtable in Chrome. That test used an earlier set of files. Mon CV, the document fields and more sample rows were added afterwards.

**Tested**
- The five CSV imports of the earlier set, on screen. All rows arrived.
- Changing Société to a link in both tables, Statut (LinkedIn) to a select and Archivée to a checkbox, on screen. No sample value was lost.
- Six of the seven calculated fields, added through the Airtable connector with the formulas above. The alerts, messages to send, company status and acceptance rates match step 6, with the fixed date and with `TODAY()`.
- The application board, on screen, as far as the draft page before **Publish**.

**Not tested click by click**
- Importing mon-cv.csv and the current version of the other files, and linking CV de référence. Documents à produire uses the same formula as the demo base, where it works.
- The Today page and the LinkedIn board. The same pages exist and work in the demo base, where Claude built them through the connector.
- Changing Poste, Lien and Taille et stade, and reordering the LinkedIn stages.
- Other languages, browsers and Airtable plans.
