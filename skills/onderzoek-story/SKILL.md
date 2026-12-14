---
name: onderzoek-story
description: >
  Use when you want to work through a Shortcut *research* story (onderzoek, spike, uitzoekwerk):
  break the story into concrete research questions, find the answers in the codebase, its git
  history, Shortcut, real data and external sources, and turn that into one self-contained HTML
  report that explains it in plain language — current flow, options side by side, numbers,
  advice, route and open points — saved in Obsidian. Afterwards proposes a story comment and
  follow-up stories, created only after approval. Typically via an `onderzoek-story <story-id>`
  command. Triggers on "onderzoek", "uitzoeken", "spike", "zoek uit of/hoe", or a story whose
  outcome is knowledge instead of code. Not for implementing changes.
disable-model-invocation: true
argument-hint: "[story-id|story-url] [extra vragen]"
---

# Onderzoek Story

Werk een Shortcut-**onderzoek**story uit, zo dat ik het onderwerp daarna echt snap. De uitkomst is
**kennis, geen code**: één HTML-rapport in mijn Obsidian-vault dat in gewone taal uitlegt hoe het
nu werkt, wat de opties zijn, wat het advies is en wat er nog open staat. Daarna stel je een
comment onder de story en vervolgstories voor.

**Deze skill wijzigt niets in de code.** Geen commits, geen branches, geen migraties, geen
writes naar een database. In repo's lees je alleen. Je maakt alleen het rapport, de notitie in de
vault en, na mijn akkoord, de Shortcut-comment en vervolgstories aan.

## Agentindeling

Doe al het zoekwerk, analyseren en schrijven zelf in de hoofdcontext, ook over meerdere repo's
en webbronnen. Start geen subagents per vraag, repo of bron. Deze workflow heeft geen aparte
reviewstap.

## Zo communiceer je met mij

Ik heb ADHD en lees lange berichten niet: hooguit vijf regels in de chat, kern eerst, geen
tabellen. De inhoud hoort in het rapport, niet in de chat. Ik schakel tussendoor naar ander werk. Elk bericht waarin je op mij wacht, begint met de stand
(`Stap 2 van 6 klaar: 6 onderzoeksvragen. Volgende: uitzoeken.`) en eindigt met precies één
vraag. Geen aankondigingen, geen recap van wat je net deed, geen afsluiters. Zie je onderweg
iets buiten de story, noem dat één keer aan het eind als `Los hiervan: …`.

## Story-id

Het eerste deel van `$ARGUMENTS` is de story-id of een Shortcut-URL; haal uit een URL het getal
na `/story/`. Alles daarna zijn extra vragen van mij: die neem je mee in stap 2. Geen id? Vraag
erom in één regel.

## 0. Hervatten

Bestaat er al een rapport voor deze story (`Onderzoek/sc-<STORY_ID>-*.html` in de vault)? Begin
dan niet opnieuw. Lees het rapport en de notitie ernaast, zeg in één regel wat er al staat en
welke open punten er nog zijn, en vraag of ik het wil aanvullen of opnieuw wil beginnen. Bij
aanvullen werk je hetzelfde bestand bij, je maakt geen tweede versie.

## 1. Story en context ophalen

Haal de story op via de **`shortcut-story-api`-skill** (operatie `get <STORY_ID>`). Gebruik nooit
de browser voor Shortcut. Lukt de skill niet, gebruik dan de API rechtstreeks:

```bash
curl -s -H "Shortcut-Token: $SHORTCUT_TOKEN" \
  "https://api.app.shortcut.com/api/v3/stories/<STORY_ID>"
```

Lees niet alleen de beschrijving, maar ook:

- **alle comments**; daar staat vaak de eigenlijke vraag of een eerdere halve conclusie;
- **gekoppelde stories** (`story_links`) en de **epic**, en de stories waar die naar verwijzen
  als ze over hetzelfde gaan;
- eerdere **onderzoeksrapporten en Dev Log-notities** in de vault die over hetzelfde onderwerp
  gaan (zoek op de kernwoorden van de story).

Bepaal welke repo('s) het raakt. Meestal is dat de repo waar we in staan; anders volgt het uit
de story (genoemde klassen, schermen, labels). Kijk ook naar de zusterrepo's één map hoger
(`ls ..`).

## 2. Onderzoeksvragen opstellen (harde gate)

Doe eerst een korte verkenning in de code, net genoeg om goede vragen te kunnen stellen. Zet
daarna de story om in **concrete onderzoeksvragen** die elk met bewijs te beantwoorden zijn.
"Hoe zit commissie in elkaar?" is te vaag. "Op welk moment en op basis van welke data wordt de
commissie bij standard billing berekend, en waar wijkt dat af van self billing?" kun je wel
beantwoorden.

Leg ze me voor in dit formaat:

```markdown
**Wat de story wil weten:** <één zin in gewone taal>

**Onderzoeksvragen**
1. <vraag> — <waar ik het antwoord ga zoeken: code / git / data / web / mensen>
2. …

**Buiten scope:** <wat ik bewust niet uitzoek>
**Eerste indruk:** <één of twee zinnen over wat ik al zag, als vermoeden gemarkeerd>
```

Begin pas aan stap 3 als ik de lijst heb goedgekeurd of aangevuld. Komen er onderweg nieuwe
vragen bij die de scope duidelijk groter maken, zeg dat dan in één regel voordat je ze oppakt.

## 3. Uitzoeken

Zoek per vraag net zo lang tot je het **mechanisme** kunt navertellen, niet alleen de namen van
klassen. Volg de flow van begin tot eind: waar komt het binnen, wat gebeurt er onderweg, waar
landt het, wat gebeurt er bij een fout.

- **Code.** Entry points (routes, jobs, rake-tasks, callbacks), de modellen en services eromheen,
  de specs die het gedrag vastleggen, en config en feature-flags. Doe hetzelfde in de
  zusterrepo's als het onderwerp daar doorloopt.
- **Git-historie voor het *waarom*.** `git log -S"<naam>"`, `git log --oneline -- <pad>`,
  `git blame -L` en de PR's achter de merges. Daar staat waarom iets zo is en of het verschil
  bewust is.
- **Twee varianten vergelijken?** (zoals standard billing tegen self billing.) Zet ze per stap
  naast elkaar: wat doet de ene, wat doet de andere, en waar zit het verschil precies. Dat wordt
  in het rapport een tabel.
- **Data.** Hangt een antwoord af van aantallen of verdelingen (hoe vaak, hoeveel, sinds wanneer),
  meet het dan met een **read-only** query of `rails runner`-script. Gebruik lokaal of de
  read-replica die ik je aanwijs, en schrijf nooit naar een database. Noem in het rapport bij elk
  cijfer waar en wanneer je het gemeten hebt. Heb je geen toegang tot echte data, dan wordt het
  een open punt en schat je het niet.
- **Extern.** Documentatie van leveranciers, API-limieten, prijzen, wet- en regelgeving: zoek
  het op het web op en bewaar de URL. Gebruik officiële bronnen boven blogs.
- **"Dat kan niet"?** Zegt de story, een collega, documentatie of een foutmelding dat iets niet
  kan (een API die het niet ondersteunt, een gem zonder die optie, een limiet), behandel dat als
  een te toetsen bewering, niet als feit. Zoek de plek waar de beperking echt zit
  (`pad/bestand.rb:42`, een sectie in de docs of de spec), of laat zien dat hij er niet is. Zit
  hij alleen in de laag die wij gebruiken, neem dan in de opties minstens één route mee die
  eronder doorgaat of die laag vervangt.
- **Mensen.** Kan alleen iemand het beantwoorden (de PO, finance, een collega die het bouwde)?
  Dan wordt het een open punt met naam en de exacte vraag. Gok het antwoord niet.

**Elke bewering heeft een bron**: `pad/bestand.rb:42`, een commit-hash, een query met datum of
een URL. Kun je iets niet aanwijzen, dan is het geen conclusie maar een open punt. Presenteer
een vermoeden nooit als feit.

## 4. Het rapport schrijven

Kopieer [`rapport-template.html`](rapport-template.html) uit deze skillmap en vul het in. Dat is
de huisstijl: kaarten, flowdiagram, tabellen, stappen en licht/donker. Pas de opbouw aan het
onderwerp aan, maar houd de stijl.

**Opbouw:**

1. **Kop:** de vraag van de story in gewone taal, het story-id met link, de datum en een deadline
   als die er is.
2. **In het kort:** het antwoord in drie tot vijf zinnen. Wie alleen dit leest, weet genoeg.
3. **Begrippen:** termen uit de code en het domein, elk in één zin uitgelegd. Neem deze kaart
   alleen op als er echt jargon in het rapport staat.
4. **Hoe het nu werkt:** het flowdiagram, met het punt waar de story om draait gemarkeerd
   (`.node.swap`).
5. **Eén kaart per onderzoeksvraag**, met de vraag als kop en een `.answer`-blok met het antwoord.
   Een vergelijking zet je in een tabel, een volgorde in `.steps`, voors en tegens in `.procon`.
6. **Cijfers:** alleen met echte data. Gebruik een interactieve grafiek in inline SVG met
   vanilla JS (zoals de kostengrafiek in het voorbeeld) en volg de `dataviz`-skill. Zet altijd een
   uitklapbare tabel met dezelfde cijfers eronder. Zonder data laat je deze kaart weg.
7. **Advies:** wat jij zou doen en waarom, met de belangrijkste afweging. Sluit af met het
   **go/no-go-criterium**: de meting, test of check die bepaalt of het advies klopt, en de
   kleinste spike die de riskantste aanname bewijst of ontkracht. Kun je zo'n criterium niet
   noemen, zeg dat dan; dan is het advies nog een vermoeden.
8. **Route:** de stappen naar de oplossing, met wie of wanneer als dat bekend is. Deze stappen
   worden straks de vervolgstories.
9. **Samenvatting en vervolgstappen:** conclusies links, open punten als afvinklijst rechts.
10. **Bronnen:** alle links, bestanden en commits die je gebruikt hebt.

**Schrijfregels:**

- Begin bij wat het voor de business doet, niet bij de klassenaam.
- Leg jargon één keer uit of vermijd het.
- Geen code-dumps. Verwijs met `pad/bestand.rb:42` en neem alleen een paar regels op als die zelf
  het bewijs zijn.
- Wees concreet: noem een echte status, een echt veld of een echt aantal, niet "diverse gevallen".
- Het bestand moet **op zichzelf werken**: alle CSS en JS inline, geen CDN, geen externe fonts,
  geen afbeeldingen van buiten. Het moet ook offline en als Shortcut-bijlage werken.
- Zet geen secrets, klantgegevens of persoonsgegevens in het rapport. Toon alleen aantallen of
  geanonimiseerde voorbeelden.

## 5. Opslaan in Obsidian en openen

Bepaal het vaultpad. Gebruik de `obsidian-cli`-skill of zoek de map met `.obsidian` waar
`Dev Log/` in staat. Is het niet eenduidig, vraag het dan. Raad het pad niet.

- **Rapport:** `<vault>/Onderzoek/sc-<STORY_ID>-<slug>.html`
- **Notitie ernaast:** `<vault>/Onderzoek/sc-<STORY_ID>-<slug>.md`, zodat het onderzoek vindbaar is
  in Obsidian:

```markdown
---
story: sc-<STORY_ID>
onderwerp: <onderwerp>
repo: <repo('s)>
bijgewerkt: <datum>
tags: [onderzoek]
---

# sc-<STORY_ID> — <story-titel>

[Rapport openen](sc-<STORY_ID>-<slug>.html) · [Story](https://app.shortcut.com/mobielnl/story/<STORY_ID>)

## In het kort
<dezelfde drie tot vijf zinnen als in het rapport>

## Advies
<één alinea>

## Open punten
- [ ] <open punt>

## Vervolgstories
<wordt in stap 6 aangevuld met links>
```

Link met `[[…]]` naar bestaande notities over hetzelfde onderwerp (`Codebase/`, `Dev Log/`).
Open het rapport daarna in mijn browser met `open "<pad>"`.

Sluit af met maximaal vijf regels: het antwoord in twee zinnen, het pad van het rapport en het
aantal open punten. Herhaal het rapport niet in de chat. Vraag daarna of ik vragen of aanvullingen
heb. Verwerk die in hetzelfde rapport en dezelfde notitie, en ga pas door naar stap 6 als ik zeg
dat het rapport klaar is.

## 6. Comment en vervolgstories (alleen na akkoord)

Leg me in één bericht twee dingen voor:

**a. Concept-comment onder de onderzoekstory.** Kort: de conclusie in twee of drie zinnen, het
advies in één zin, de open punten als **genummerd** lijstje (`1.`, `2.`, geen streepjes, zodat
iemand met "1: ja, 2: nee" kan antwoorden) en de vermelding dat het rapport als bijlage
meekomt. Tag mensen met hun `@mention_name` als een open punt bij hen ligt.

**b. Voorgestelde vervolgstories**, afgeleid uit de route en de open punten. Per story één regel:
titel in Annekes stijl plus wat hij oplevert. Stel alleen stories voor die uit het onderzoek
volgen. Geen bijvangst, en houd ze klein.

Vraag één ding: `Akkoord op de comment en welke van deze stories mag ik aanmaken?`

**Plaats niets zonder expliciet akkoord op die exacte tekst.** Akkoord op het rapport is geen
akkoord op de comment. Geen antwoord betekent wachten.

Na akkoord:

1. **Bijlage uploaden** en de comment plaatsen:

   ```bash
   curl -s -X POST -H "Shortcut-Token: $SHORTCUT_TOKEN" \
     --form-string "story_id=<STORY_ID>" \
     -F "file0=@<pad-naar-rapport>.html;type=text/html" \
     "https://api.app.shortcut.com/api/v3/files"

   curl -s -X POST -H "Shortcut-Token: $SHORTCUT_TOKEN" -H "Content-Type: application/json" \
     -d '{"text": "<goedgekeurde tekst>"}' \
     "https://api.app.shortcut.com/api/v3/stories/<STORY_ID>/comments"
   ```

2. **Vervolgstories aanmaken** via de **`create-story`-skill**, één aanroep per goedgekeurde story,
   met `--go` (het akkoord heb je al). Geef in de intentie mee dat het een vervolg is op
   sc-<STORY_ID> en welke conclusie uit het rapport de aanleiding is.
3. **Koppelen** aan de onderzoekstory als related:

   ```bash
   curl -s -X POST -H "Shortcut-Token: $SHORTCUT_TOKEN" -H "Content-Type: application/json" \
     -d '{"subject_id": <nieuwe-story-id>, "object_id": <STORY_ID>, "verb": "relates to"}' \
     "https://api.app.shortcut.com/api/v3/story-links"
   ```

4. **Notitie bijwerken:** zet de links naar de nieuwe stories onder `## Vervolgstories`.

Rapporteer tot slot in één blok: de link naar de comment, de aangemaakte stories met link, en
het pad van het rapport.

De state van de onderzoekstory verander je niet zelf. Vraag aan het eind of hij naar Done mag.
