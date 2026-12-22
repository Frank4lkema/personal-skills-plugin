---
name: feedback-story
description: >
  Use when you want to pick up a Shortcut *feedback* story — a request, remark or wish from
  a user, customer, PO or support — where you first check whether it fits a small scope
  before building anything, and may conclude that no code change is needed. Typically via a
  `feedback-story <story-id>` command. Triggers on user feedback, a small change request or
  a remark to follow up — not a planned feature and not a defect.
disable-model-invocation: true
argument-hint: "[story-id]"
---

# Feedback Story

Workflow voor één Shortcut **feedback**-story: een melding of wens van een gebruiker, klant,
PO of support. Gelijk aan de gedeelde basis, met **één extra stap (2b)**: eerst vaststellen
of dit binnen een **klein bestek** past, vóórdat er een plan komt.

Anders dan bij feature en bug hoeft dit **niet altijd code op te leveren**. Past het niet in
klein bestek, of is er helemaal geen wijziging nodig, dan eindigt de story hier met een
comment onder de story en een Obsidian-notitie — zie "Afslag" hieronder.

## Story-id

De story-id krijg je mee als argument bij het command (in Claude Code als `$ARGUMENTS`;
in Pi als de tekst die onder deze skill wordt toegevoegd). Gebruik die waarde overal waar
de basis-workflow `<STORY_ID>` schrijft. Ontbreekt de id of is hij niet eenduidig, vraag
er dan om voordat je begint.

## Shortcut-comments — altijd eerst goedkeuring

**Plaats nooit een comment in Shortcut zonder mijn expliciete goedkeuring voor die exacte
tekst.** Deze regel geldt voor de hele feedback-story-workflow, inclusief de Afslag bij
uitkomst A of B en de PO-/rechtencomment uit basis-stap 10. Waar de gedeelde basis opdracht
geeft om een Shortcut-comment te plaatsen, geldt eerst deze goedkeuringsgate:

1. Toon de story-id en de volledige concepttekst in de chat.
2. Vraag of je deze tekst onder die story mag plaatsen en wacht op mijn expliciete akkoord.
3. Plaats alleen de goedgekeurde tekst. Verander je de tekst, vraag dan opnieuw akkoord.

Akkoord op de scope, het plan of de implementatie is geen toestemming om een comment te
plaatsen. Geen antwoord betekent wachten, niet plaatsen. Wil ik geen comment, sla het
plaatsen over en vermeld dat eerlijk in het eindrapport; presenteer een concept nooit als
geplaatst. Dit geldt ongeacht of je MCP of de REST API gebruikt.

## Uitvoeren

Lees de gedeelde workflow en volg die stappen met bovenstaande goedkeuringsgate:

**Lees:** `story-base.md` (in deze skill-map, naast dit bestand). Het is een
gegenereerde kopie van `skills/_shared/story-base.md` — wijzigingen horen in die bron.

Volgorde voor een feedback-story:

0. Hervatten-check — ligt er al werk voor deze story? (basis-stap 0)
1. Story ophalen met curl via de Shortcut **REST API** (géén browser, niet via de `shortcut-story-api`-skill)
2. Zelf analyseren en uitleggen in de hoofdcontext (read-only) — richt de analyse
   op **wat de melder écht vraagt**, niet op de letterlijke formulering. Feedback is vaak
   een voorgestelde oplossing; zoek het onderliggende probleem.
3. **→ STAP 2b hieronder: scope-check (harde gate).** Hier splitst de route:
   - **Past in klein bestek** → door met stap 4 en verder.
   - **Te groot of geen wijziging nodig** → **Afslag** (zie onder): comment na mijn akkoord + Obsidian.
4. Plan opstellen via **Plannotator** (annotate → verwerken + beslissingenlog onderaan → akkoord)
5. Branch aanmaken uit Shortcut (moet `sc-<STORY_ID>` bevatten)
6. Plan laten uitvoeren door één uitvoerder op een goedkoper model (Sonnet, of Haiku bij puur
   mechanisch werk); daarna zelf de diff en checks controleren — **blijf binnen het bestek
   dat je in 2b hebt vastgesteld** en geef dat bestek mee in de prompt. Loopt het tijdens de uitvoering alsnog uit, stop dan en
   neem de Afslag alsnog; maak het niet stilzwijgend groter.
7. Eén read-only reviewer, bij voorkeur van een andere provider (Gemini 4 Neon via Antigravity) met terugval op Claude; bevindingen direct in de Obsidian Dev Log; daarna **Plannotator Review**; fixes zelf uitvoeren
8. Pull request maken, plus de `**Risk:**`-regel als de repo een `change-risk`-skill heeft (basis-stap 7a)
9. Wachten op Greptile
10. Greptile-comments samen beoordelen en pas na mijn expliciete akkoord verwerken
11. Nieuwe route? → PO-/rechtencomment voorleggen en alleen na mijn akkoord onder de story plaatsen
12. Naar staging? → vragen of het gedeployed moet, op welk sprint-kanaal en onder welke naam
13. Testen — eerst vragen met welke gebruiker, daarna mij om een UI-check vragen
14. Vastleggen in Obsidian (type: feedback) — zet bij "Validatie / scope-check" de uitkomst
    van stap 2b, en bij "Uitkomst" `geïmplementeerd`. Ruim daarna automatisch de story-worktree
    op volgens basis-stap 13a.

---

## Stap 2b — Scope-check (harde gate vóór het plan)

Doel: **voorkomen dat een kleine melding stilletjes een groot project wordt.** Feedback komt
binnen als losse wens; het is niet aan mij om daar zelf een epic van te maken.

Bepaal op basis van stap 2 in welk van de drie bakjes deze story valt. Wees eerlijk — bij
twijfel is het **te groot**, want de PO kan altijd zeggen "doe toch maar".

### A. Geen wijziging nodig

Kies dit als één van deze waar is:

- Het gemelde gedrag **werkt zoals bedoeld** (en de melder verwachtte iets anders).
- Het is **dubbel** met een bestaande story of al opgelost.
- Het is een **productbeslissing**, geen technische kwestie — de PO moet eerst bepalen óf
  dit gewenst is.

→ Neem de **Afslag** hieronder.

### B. Te groot voor klein bestek

Kies dit als één van deze waar is:

- Er is een **schema-/migratiewijziging** of een wijziging in een **API-contract** nodig.
- Er moet een **nieuwe pagina, flow of route** bij, in plaats van iets bestaands aanpassen.
- Er is een **nieuwe dependency** of een **architectuurbeslissing** nodig.
- Het raakt **meerdere onderdelen, teams of lopende stories**.
- De acceptatiecriteria zijn zo onduidelijk dat je ze **zelf zou moeten verzinnen**.
- Je schat het werk op **meer dan ongeveer een dag** of op meer dan een handvol bestanden.

→ Neem de **Afslag** hieronder. Ga niet zelf refinen en ga geen plan schrijven.

### C. Past in klein bestek

Geen van de punten onder A of B is waar: het is een afgebakende aanpassing in bestaande code,
met duidelijke acceptatiecriteria.

→ Vat in twee of drie zinnen samen **wat je precies wel en niet gaat doen** (dat is het
bestek), bevestig dat kort met mij, en ga door naar basis-stap 3 (plan via Plannotator).
Bewaar die samenvatting voor het Obsidian-logboek.

**Harde gate:** ga niet naar het plan (basis-stap 3) zonder een expliciete uitkomst van deze
scope-check. Twijfel je tussen B en C, leg de keuze dan aan mij voor in plaats van hem zelf
te maken.

---

## Afslag — story eindigt zonder code (uitkomst A of B)

1. **Conceptcomment voorleggen, pas na akkoord plaatsen.** Houd het kort: één of twee regels,
   genoeg voor de PO om een beslissing te nemen. Geen implementatiedetails, geen
   analyse-samenvatting. Toon eerst de exacte tekst en de story-id en vraag toestemming om
   te plaatsen. Wacht op mijn antwoord; gebruik onderstaande MCP/API pas na expliciet akkoord.
   Wil ik geen comment, sla het plaatsen over en ga verder met stap 2.
   - Uitkomst A: `Geen wijziging nodig: <reden in één zin>.`
   - Uitkomst B: `Past niet binnen klein bestek: <reden in één zin>. Nodig: <beslissing of refinement door de PO>.`
   - Via Shortcut MCP: gebruik de "add comment to story"-tool op story `<STORY_ID>`.
   - Fallback via API:
     ```bash
     curl -s -X POST \
       -H "Content-Type: application/json" \
       -H "Shortcut-Token: $SHORTCUT_TOKEN" \
       -d '{"text":"Past niet binnen klein bestek: <reden>. Nodig: <beslissing PO>."}' \
       "https://api.app.shortcut.com/api/v3/stories/<STORY_ID>/comments"
     ```
2. **Leg het vast in Obsidian** volgens basis-stap 13, met:
   - `Type: feedback`
   - `Uitkomst: geen wijziging — <A: werkt zoals bedoeld / dubbel / PO-beslissing, of B: te groot>`
   - `Branch: n.v.t.` en `PR: n.v.t.`
   - Onder "Validatie / scope-check": welke criteria uit 2b de doorslag gaven.
   - Ruim na succesvol opslaan een eventueel bestaande story-worktree automatisch op volgens
     basis-stap 13a. Zonder aparte worktree is dit `n.v.t.`.
3. **Sla de stappen 4 t/m 13 over.** Geen branch, geen PR, geen staging-deploy, geen test.
4. **Rapporteer** aan mij: de uitkomst, de reden, de geplaatste comment (of dat op mijn verzoek
   geen comment is geplaatst) en het pad van de Obsidian-notitie.

> Verandert de PO daarna van gedachten ("doe toch maar")? Dan start je de story opnieuw op —
> basis-stap 0 ziet dat er nog geen branch of PR is en je begint gewoon bij het plan.
