<!-- GEGENEREERD uit skills/_shared/story-base.md — niet handmatig bewerken. Bewerk de bron en draai `npm run sync`. -->

# Story-workflow — gedeelde basis

Dit is de gedeelde basis voor `feature-story`, `bug-story` en `feedback-story`. Een wrapper-skill leest
dit bestand, geeft de **story-id** mee en geeft aan welke stappen worden ingevoegd of
overgeslagen. Vervang overal `<STORY_ID>` door de door de wrapper meegegeven story-id.

## Pas aan je harness aan

Deze workflow draait in meerdere agents (o.a. Claude Code en Pi). Twee dingen verschillen
per harness — stem je aanpak daarop af:

- **Agentindeling: hoofdagent + één uitvoerder + één reviewer.** De hoofdagent draait op het
  model dat ik in de chat heb gekozen en doet zelf het onderzoek, de analyse, de planning, de
  controle van het resultaat, de UI-tests en alle reviewfixes. Start daar geen aparte agents
  voor, ook niet per deelvraag of repo. Twee stappen gaan wel naar een subagent met een verse
  context:
  - **Uitvoeren (stap 5)** gaat naar één uitvoerder op een **goedkoper model**: standaard
    Sonnet, Haiku alleen bij puur mechanisch werk.
  - **De onafhankelijke review (stap 6)** gaat naar één read-only reviewer, bij voorkeur op
    een model van een **andere provider** dan de hoofdagent (hoofdagent Claude → reviewer
    Google/Gemini 4 Neon), met terugval op de eigen provider als die andere provider geen
    ruimte heeft. Zie stap 6 voor de volgorde per harness.

  Er schrijft altijd maar één agent tegelijk: wijzig zelf niets in de worktree zolang de
  uitvoerder bezig is. Heeft het harness geen subagents, voer het plan dan zelf uit, doe zelf
  de review en meld dat het goedkopere model niet is gebruikt en de review niet onafhankelijk
  is. Faalt ook de terugval-reviewer, schakel dan niet stilzwijgend over: meld de fout en
  vraag hoe verder te gaan.
- **Kwaliteitschecks.** Draaien er hooks die automatisch formatten, linten, testen en
  route-detectie doen (typische Claude Code-setup)? Vertrouw daarop. Zo niet (bv. Pi)?
  Draai de stack-specifieke formatter, linter, tests en route-check dan zélf expliciet, en
  zeg pas "klaar" als de relevante checks slagen.

Deze basis is het *recept* en bepaalt de volgorde. Werk met een zichtbare TODO-lijst zodat
geen stap wordt overgeslagen; voeg geen tijdelijk `TODO.md` aan de repository toe.

### Zo communiceer je met mij

De workflow loopt over meerdere sessies en ik schakel ertussen naar ander werk. Ga er dus
van uit dat ik niet meer weet waar we waren. Elk bericht moet zonder de vorige te lezen
duidelijk zijn.

- **Houd elk bericht heel kort.** Ik heb ADHD en lees lange berichten niet. Hooguit vijf
  regels in de chat, kern eerst, geen tabellen. Lange stukken horen in een bestand of de
  Obsidian-notitie; in de chat zet je alleen de kern en het pad.
- **Begin met de stand of de actie.** Wacht je op mij, dan begint je bericht met een
  voortgangsregel: `Stap 6 van 13 klaar: reviewer heeft 2 punten gevonden, beide gefixt.
  Volgende: PR openen.` Daarna komt pas de toelichting. De TODO-lijst laat het hele plan
  zien, dus herhaal dat plan niet in tekst.
- **Eindig met één concrete vraag of actie.** Als je op mij wacht, sluit je af met precies
  één ding dat ik nu kan doen of beslissen, bijvoorbeeld `Akkoord op het plan?` of
  `Met welk e-mailadres mag ik testen?`. Zet er geen tweede vraag naast en eindig niet met
  "laat maar weten" of "hoop dat dit helpt".
- **Bijvangst bewaar je tot het eind.** Zie je tijdens een stap een tweede probleem buiten
  de story, maak dan eerst de huidige stap af. Noem het daarna één keer, apart, als
  `Los hiervan: <probleem>. Wil je daar een story van?` Pak het niet ongevraagd op.
- **Meld fouten feitelijk.** Noem de plek, wat je verwachtte, wat je kreeg, de oorzaak en de
  fix. Bijvoorbeeld: `Faalt op spec/models/order_spec.rb:42: verwacht 200, kreeg 401.
  Oorzaak: auth-header ontbreekt.` Schrijf geen "helaas", "oeps" of "er lijkt iets mis te
  gaan".
- **Stop na drie mislukte pogingen.** Faalt dezelfde test of check drie keer achter elkaar
  na een fixpoging, ga dan niet verder met de code. Benoem de aanname die waarschijnlijk niet
  klopt en doe één gerichte diagnose of stel mij één diagnostische vraag.
- **Toon kleine groepen, maar laat niets weg.** Toon per groep hoogstens vijf punten, met
  het belangrijkste eerst. Bundel verwante punten. Dit gaat alleen over de presentatie: wat
  ertoe doet blijft in het onderzoek, de review en de Obsidian-notitie staan.
- **Geen aankondiging, recap of afsluiter.** Begin niet met "Ik ga nu…" of "Goede vraag".
  Vat na een stap niet samen wat je net hebt gedaan. Schrijf ook geen afsluitende
  beleefdheden.

Uitzondering: de uitleg in stap 2 en het plan in stap 3 mogen zo lang zijn als nodig. Gebruik
daar koppen, zodat ik kan scannen. Gaan je stijlregels en een harde gate uit deze workflow
tegen elkaar in, dan wint de gate. Een veiligheidsvraag of een bevestiging vóór een
destructieve actie sla je dus nooit over om kort te blijven.

**Check vóór het versturen:** lees alleen de eerste en de laatste regel. Weet ik daarmee wat
er net gebeurd is en wat ik nu moet doen? Zo niet, herschrijf het begin of het einde.

**Geldt voor élke comment onder een Shortcut-story:** stel je meer dan één vraag, nummer ze
dan (`1.`, `2.`, `3.`) in plaats van streepjes. Dan kan de PO of collega antwoorden met
"1: ja, 2: nee" zonder de vraag te herhalen. Eén vraag blijft gewoon een zin.

**Geldt voor élke commit in deze workflow (niet alleen de PR-stap):** zet NOOIT een
`Co-authored-by: ... Anthropic`/`Claude`-trailer of andere AI-attributie ("Generated with
Claude" e.d.) in een commit-message. Commit op naam van de gebruiker, zonder co-author.

**Geldt voor élke regel code die je schrijft: geen inline code-comments.** Zet geen
uitleg-comments in de code (`#`, `//`, `/* */`, `<!-- -->`) — ook niet "even voor de
duidelijkheid", ook niet boven een methode, en ook niet in tests, migrations, views of
config. Dat is niet onze huisstijl en ik wil het niet terugzien in de diff. Laat de code
zichzelf uitleggen met duidelijke namen en kleine methodes. Moet er echt iets toegelicht
worden, dan hoort dat in de PR-beschrijving, onder de story of in de review-thread — niet
in het bestand.

- **Enige uitzondering:** comments die functioneel iets dóén, geen uitleg zijn. Denk aan
  `# frozen_string_literal: true`, `rubocop:disable`/`eslint-disable`, `@ts-expect-error`,
  annotaties die tooling leest, licentieheaders en comments die een generator zelf plaatst.
- **Bestaande comments laat je staan.** Ruim ze niet op als bijvangst van deze story; dat
  maakt de diff groter dan de wijziging.

**Alle tests zijn te allen tijde in het Engels.** Schrijf nieuwe en gewijzigde tests
volledig in het Engels: onder andere bestandsnamen, `describe`/`context`/`it`-teksten,
testnamen, helpernamen, variabelen en testdata die je zelf bedenkt. Niet-Engelse letterlijke
applicatietekst mag alleen in een assertion of fixture staan als juist die tekst onderdeel is
van het te testen gedrag. Vertaal geen onaangeraakte bestaande tests als bijvangst, maar laat
in een test die je wél wijzigt geen zelfgeschreven Nederlandse testtekst achter.

**Voeg geen onnodige error handling toe.** Handel alleen fouten af die aantoonbaar verwacht
en herstelbaar zijn én waarvoor de story of een bestaand contract specifiek gedrag vereist.
Voeg dus geen speculatieve guards, brede `rescue`/`catch`, stil ingeslikte exceptions,
fallbackwaarden, retries of "log and continue" toe voor theoretische situaties. Laat
onverwachte fouten zichtbaar falen en vertrouw op bestaande framework- en applicatiegrenzen.
Bestaande defensieve code ruim je niet op als bijvangst; moet je die voor deze wijziging
uitbreiden, onderbouw dan in het plan welk concreet foutscenario wordt afgehandeld.
Gebruik bestaande defaults tenzij het contract een afwijking vereist. Zorg bij verwachte
operationele fouten voor passende signalering en retries volgens de applicatieconventies;
vereenvoudigen is geen reden om noodzakelijke foutafhandeling of beveiliging weg te halen.

### Ontwerp- en testafspraken uit collegiale reviews

Deze afspraken gelden bij analyse, planning, uitvoering en self-review. Geef ze ook mee aan
de read-only reviewer. Projectspecifieke conventies blijven projectspecifiek:
maak van één reviewvoorkeur geen universeel verbod.

**Ontwerpheuristiek:** “Solve the task correctly, but your score gets worse as LOC and
Halstead complexity increase.” Kies bij gelijkwaardig correct gedrag de eenvoudigste,
goed leesbare oplossing met zo min mogelijk onnodige code en complexiteit. Dit is geen
opdracht tot codegolf: verkort niet met onleesbare one-liners en schrap geen noodzakelijke
tests, validaties of foutafhandeling om een metric te verbeteren.

- **Leesbaarheid vóór DRY.** Begin met directe, domeinspecifieke code en duidelijke namen.
  Voeg een abstractie toe als die een herkenbare verantwoordelijkheid of betekenisvolle
  herhaling vereenvoudigt, niet alleen om minder regels te schrijven. Een kleine duplicatie
  is beter dan een generieke constructie die de bedoeling verbergt. Gebruik guards voor
  uitzonderingen; schrijf normale alternatieve paden als duidelijke `if/else`-takken in
  plaats van geneste ternaries of slimme booleanvergelijkingen.
- **Onderzoek eerst het bestaande contract.** Lees een recente vergelijkbare implementatie
  en de relevante callers voordat je een ontwerp kiest. Controleer domeintermen, predicates,
  parameter- en returntypen, scopes en ondersteunde toestanden zoals gearchiveerde records.
  Hergebruik passende patronen, maar kopieer geen bekende legacy-afwijking alleen voor
  consistentie. Bij twijfel: benoem de afwijking en bespreek die in het plan.
- **Begrijp de oorzaak en domeinbetekenis.** Vertaal acceptatiecriteria naar concrete gevallen;
  onderscheid bijvoorbeeld huidige van nieuwe gegevens en actieve van alle records.
  Reproduceer bij een bug het falende scenario en volg de betrokken toestandsovergangen
  voordat je een guard of workaround toevoegt. Controleer suggesties van AI, reviewers en
  linters tegen het werkelijke gedrag; een toolvoorstel is geen inhoudelijke onderbouwing.
- **Houd verantwoordelijkheden gescheiden.** Jobs orchestreren: haal benodigde gegevens op
  en geef ze door aan services met een afgebakende domeintaak. Geef objecten of andere
  afhankelijkheden expliciet mee waar dat past; IDs op een async-grens verplichten interne
  services niet om ook IDs te ontvangen. Stop geen businessbeslissingen in transportwrappers
  of views en laat een service niet onnodig zelf clients of verborgen afhankelijkheden bouwen.
- **Test betekenisvol gedrag op het passende niveau.** Benoem voor iedere nieuwe test welke
  concrete regressie of welk contract hij beschermt. Test businessregels bij hun eigenaar
  en kies het goedkoopste testniveau dat het relevante gedrag daadwerkelijk bewijst. Gebruik
  bij bugfixes het oorspronkelijke foutscenario, inclusief relevante eventvolgorde. Voeg niet
  automatisch brede request specs toe voor statische markup, CSS-klassen, losse links of
  reeds afgedekt gedrag; doe dat alleen als het de relevante regressie beschermt en bij de
  projectafspraken past. Dit is geen algemeen verbod op request-, feature- of UI-tests.
- **Gebruik geen `:unprocessable_entity` meer.** Dit statussymbool (422) is sinds Rack 3.1
  deprecated; gebruik `:unprocessable_content`. Dat geldt overal waar je een status-symbool
  noemt: `head`, `render ... status:`, `redirect_to ... status:`, `assert_response` en
  `have_http_status`. Neem bestaande `:unprocessable_entity` in code die je toch aanraakt
  mee; ga er niet buiten de story naar zoeken. Draait de app nog op Rack < 3.1
  (`grep -n "^    rack " Gemfile.lock`), dan bestaat `:unprocessable_content` nog niet:
  houd dan de bestaande conventie aan.

---

## 0. Hervatten? — eerst kijken of er al werk ligt

Deze workflow loopt vaak over meerdere sessies: ik moet een plan goedkeuren, Greptile
reageert asynchroon, ik moet zeggen met welke gebruiker je mag testen en het daarna zelf in
de UI nalopen, en soms plak jij output terug. Begin daarom **nooit blind bij stap 1** —
controleer eerst of er al werk voor `sc-<STORY_ID>` bestaat.

```bash
git fetch --quiet origin 2>/dev/null || true
git branch --all --list "*sc-<STORY_ID>*"                     # bestaande branch?
gh pr list --search "sc-<STORY_ID>" --state all \
  --json number,state,url,headRefName 2>/dev/null             # bestaande PR?
ls -1 plan-sc-<STORY_ID>.md 2>/dev/null                       # bestaand plan?
```

Bepaal op basis van wat je vindt waar je verder gaat:

| Gevonden | Verder bij |
| --- | --- |
| Niets | Stap 1 — normaal beginnen |
| Alleen een plan-bestand | Stap 3 — plan afmaken en laten annoteren |
| Branch, geen PR | Stap 5 — uitvoeren; kijk eerst met `git log` en `git diff main...HEAD` wat er al staat |
| Open PR, nog geen Greptile-reactie | Stap 8 — wachten op review |
| Open PR mét Greptile-comments | Stap 9 — comments samen beoordelen |
| PR gemerged of gesloten | Stap 10–13 — route/PO-check, staging, test, Obsidian |

**Harde regels bij hervatten:**
- Meld wat je gevonden hebt en welk instappunt je voorstelt, en **wacht op mijn bevestiging**
  voordat je stappen overslaat. Ga nooit stilzwijgend halverwege verder.
- Een gevonden plan-bestand betekent **niet** dat ik het heb goedgekeurd. De goedkeuringsgate
  van stap 3 sla je nooit over op basis van het bestaan van dat bestand — vraag expliciet of
  het plan al akkoord is.
- Haal de story (stap 1) **altijd** op, ook bij hervatten: je hebt de titel, de
  acceptatiecriteria en de branch-naam nodig.
- Bestaat er al een branch? Gebruik díe, maak geen tweede.

## 1. Story ophalen (Shortcut — via de API-skill)

Haal Shortcut-story `sc-<STORY_ID>` op via de **`shortcut-story-api`-skill** met operatie
`get <STORY_ID>`. Die skill haalt de story via de Shortcut **REST API** op
(`GET /stories/{id}`).

- **Claude Code:** roep de Skill-tool aan (skill `shortcut-toolkit:shortcut-story-api`,
  args `get <STORY_ID>`).
- **Andere harnessen (bv. Pi):** `read` de locatie van die skill zoals je harness die in
  de lijst met beschikbare skills toont, en volg de operatie `get <STORY_ID>`.

**Harde regel — geen browser voor Shortcut.** Gebruik NOOIT browser-automatisering
(navigeren naar app.shortcut.com) om een story te lezen. Alleen de `shortcut-story-api`-skill
of, als terugval, dezelfde API rechtstreeks:

```bash
curl -s -H "Shortcut-Token: $SHORTCUT_TOKEN" \
  "https://api.app.shortcut.com/api/v3/stories/<STORY_ID>"
```

Lukt ook dat niet (geen token / geen netwerk)? Vraag mij dan de storytekst te plakken —
ga niet zelf de browser in.

Bewaar de relevante storydata (waaronder `formatted_vcs_branch_name`) en vat kort samen:
titel, doel, acceptatiecriteria.

## 2. Analyseren en uitleggen

Leg in eigen woorden uit **wat er technisch moet gebeuren**:
- Welke onderdelen/bestanden raakt dit waarschijnlijk?
- Welke aannames of open vragen zijn er?
- Welke risico's / edge cases?
- Welke bestaande implementatie en contracten zijn het uitgangspunt, en welk concreet
  gedrag moet op welk testniveau worden beschermd? Pas de ontwerp- en testafspraken hierboven toe.
- Raakt dit een **interface**? Stel dan nu al vast of het een **Pulse-interface** is
  (zie stap 5) en verwerk dat in je plan.

Verken als hoofdagent zelf de codebase **read-only**, beknopt, en lees alleen wat relevant
is voor de story. Gebruik `read` en gerichte zoekcommando's. Onderbouw oorzaak/gedrag,
relevante bestanden, aannames, risico's en edge cases met concrete bronverwijzingen en
vertaal die zelf naar het plan. Delegeer dit niet: de uitvoerder in stap 5 kent alleen jouw
plan, dus wat je hier vindt en niet opschrijft, is hij kwijt.

> **Bug-story voegt hier een stap 2b in (read-only validatie-script) — zie de bug-wrapper.**
> Feature-story slaat 2b over en gaat direct door naar stap 3.

## 3. Plan opstellen (via Plannotator)

Stel een concreet, stapsgewijs implementatieplan op en laat mij het annoteren met
**Plannotator**:

1. Schrijf het plan naar een markdown-bestand buiten de repository of in een genegeerde
   scratchpad (bv. `plan-sc-<STORY_ID>.md`).
2. Open het ter annotatie: `plannotator annotate <pad-naar-plan>.md`
3. Verwerk de teruggekomen annotaties in het plan.
4. Herhaal 2–3 tot ik akkoord ben.

### Beslissingenlog onderaan het plan

Kwam er feedback via Plannotator, verwerk die dan niet alleen in het plan zelf, maar zet hem
ook onderaan het plan in een vaste sectie, zodat ik in één oogopslag zie welke beslissingen
er zijn genomen:

```markdown
## Feedback & beslissingen

1. **Vraag/feedback:** <mijn annotatie, kort samengevat of letterlijk>
   **Antwoord:** <wat je ermee hebt gedaan en waarom — welke keuze, waar in het plan>
2. **Vraag/feedback:** …
   **Antwoord:** …
```

- Eén item per annotatie; bundel alleen annotaties die over precies hetzelfde gaan.
- Elke annotatieronde vult de lijst aan; haal eerdere items niet weg. Draait een latere
  ronde een eerdere beslissing terug, zeg dat in het nieuwe antwoord.
- Neem je feedback niet (volledig) over, zeg dat expliciet in het antwoord, met de reden.
- Geen feedback gehad? Laat de sectie dan weg.

### Het plan bevat de concrete code — niet alleen een beschrijving

Ik wil in het plan **zien hoe de code eruit komt te zien**, zodat ik op de code zelf kan
annoteren in plaats van op een samenvatting. Een plan dat alleen beschrijft *wat* er gaat
gebeuren ("we voegen validatie toe aan het formulier") is niet genoeg.

Geef daarom per stap:

- Het **bestandspad**, en of het bestand nieuw is of wordt gewijzigd.
- De **daadwerkelijke code** in een codeblok:
  - **Nieuw bestand** → de volledige inhoud zoals die eruit komt te zien.
  - **Bestaand bestand** → een diff-achtig fragment met genoeg omliggende regels om te zien
    waar het landt, en wat er precies weg gaat en bij komt.
- Bij een keuze tussen aanpakken: laat het verschil in code zien, niet alleen in woorden.

Wat je **niet** hoeft uit te schrijven: puur mechanisch werk waar niets aan te beslissen valt
(imports bijwerken, een string op tien plekken hernoemen, gegenereerde bestanden). Benoem dat
in één regel. Alles wat het ontwerp bepaalt — namen, signatures, datamodel, componentkeuze,
control flow, queries — hoort er wél als code in.

Deze code is een **voorstel**, geen uitvoering: schrijf in deze stap nog niets naar de
repository en maak nog geen branch. Dat gebeurt pas in stap 4 en 5.

> Raakt het een Pulse-interface (zie stap 5)? Laat de code dan al met Pulse-componenten zien
> (`ui.<naam>`, `Pulse::FormBuilder`), niet met losse HTML/Tailwind die je later nog omzet.
>
> Bevat het plan een migratie (zie stap 5)? Laat die dan al in de Strong Migrations-veilige
> vorm zien, inclusief eventuele opsplitsing in meerdere migraties of deploys.

### Het plan is de opdracht voor de uitvoerder

In stap 5 bouwt een goedkoper model dit plan, zonder deze chat of je analyse te kennen. Zet
daarom alles wat hij nodig heeft in het plan zelf:

- het doel en de acceptatiecriteria van de story;
- de stappen in de volgorde waarin ze gebouwd worden, met de testcode erbij;
- bij mechanisch werk: welke bestanden het raakt;
- wat bewust **niet** verandert, als de uitvoerder dat anders zou kunnen meenemen;
- de exacte commando's voor de gerichte checks.

Laat geen keuzes open ("kies een passende naam"): die maak jij, of je legt ze aan mij voor.
Sluit het plan af met één regel over het model, zodat ik die met Plannotator kan aanpassen:

```markdown
**Uitvoerder:** Sonnet — <reden in een halve zin>
```

Kies **Sonnet**, tenzij het plan alleen mechanisch werk bevat waar niets aan te beslissen valt
(teksten, hernoemen, een configwaarde): dan volstaat **Haiku**. Bij twijfel is het Sonnet.

**Harde gate:** ga pas naar stap 4 nadat ik het geannoteerde plan heb goedgekeurd.

## 4. Branch aanmaken (uit Shortcut)

Maak een feature-branch met een naam die de **story-id** bevat, zodat de branch bij het
pushen automatisch aan de story wordt gekoppeld. Verzin dus geen losse naam.

Gebruik de branch-naam die Shortcut aanlevert in de storydata uit stap 1 (meestal het veld
`formatted_vcs_branch_name`). Is dat veld er niet, bouw dan zelf een naam van de vorm
`sc-<STORY_ID>/<korte-slug>`. **Geen browser** om dit op te zoeken.

Is de repo ingericht voor **worktrees** (`wg` beschikbaar én een `.config/setup.sh` in de
primaire checkout), maak de branch dan in een eigen worktree. Die krijgt zijn eigen poort,
zodat de story naast ander werk kan draaien zonder de hoofdcheckout te raken. Zo niet, dan
gewoon een branch in de huidige checkout:

```bash
# BRANCH bevat de story-id; hij MOET sc-<STORY_ID> bevatten
PRIMARY="$(git worktree list --porcelain | sed -n '1s/^worktree //p')"
if command -v wg >/dev/null 2>&1 && [ -f "$PRIMARY/.config/setup.sh" ]; then
  wg new "$BRANCH"
  wg path "$BRANCH"
else
  git switch -c "$BRANCH" 2>/dev/null || git switch "$BRANCH"
fi
```

Ging het via `wg`? Draai **alle** vervolgstappen in het pad dat `wg path` teruggaf, niet in
de primaire checkout. Meld dat pad en de poort (`wg env "$BRANCH"` toont `WG_PORT`) in je
samenvatting, zodat ik weet waar de story draait. Bewaar ook het primaire checkout-pad,
het exacte story-worktree-pad en de branchnaam voor het opruimen na stap 13.

Harde eis: de branch-naam bevat `sc-<STORY_ID>`. Controleer dit; ontbreekt het, stop dan
en vraag mij om de juiste naam — anders linkt Shortcut de branch niet.

## 5. Plan uitvoeren

Laat het goedgekeurde plan op deze branch bouwen door **één uitvoerder** op het model uit de
regel `**Uitvoerder:**` in het plan. Jij houdt de regie en controleert het resultaat. Ontbreekt
die regel (ouder plan), gebruik dan Sonnet.

De code wordt gebouwd zoals die **in het goedgekeurde plan staat** — dat is waar ik akkoord op
heb gegeven. Moet het toch anders (de code werkt niet, een aanname klopt niet, er is een betere
aanpak), leg mij dan eerst de reden en het verschil voor, in plaats van stilzwijgend iets
anders te bouwen dan ik heb goedgekeurd.

### Uitvoerder starten

- **Claude Code:** de Agent-tool met `subagent_type: "general-purpose"` en `model: "sonnet"`
  (of `"haiku"`). Gebruik geen `fork`: die draait altijd op het model van de hoofdagent.
- **Paseo, als je harness zelf geen subagent op een ander model kan starten:** `create_agent`
  met `provider: claude/<model-id>`, in de workspace van de story-worktree. Zoek het actuele
  Sonnet- of Haiku-id op met `list_models` en de modus met `inspect_provider`.
- **Pi met pi-subagents:** de rol `worker`, op het model dat daar in Pi voor is ingesteld. Dat
  hoeft geen Sonnet of Haiku te zijn, zolang het goedkoper is dan de hoofdagent.

Start het goedkope model niet, bijvoorbeeld door een limiet? Meld dat en vraag of je zelf mag
bouwen; schakel niet stilzwijgend over op het duurdere model.

Geef de uitvoerder in de prompt mee:

- het **absolute pad** van het goedgekeurde plan, van de story-worktree en van dit bestand
  (`story-base.md`), plus de branchnaam;
- dat hij het plan volledig leest, en uit dit bestand **alleen** de harde regels voor code en
  tests, de "Ontwerp- en testafspraken uit collegiale reviews" en de onderdelen over Pulse en
  Strong Migrations in deze stap. De rest van de workflow is niet voor hem;
- dat hij de projectinstructies (`AGENTS.md`/`CLAUDE.md`) volgt en bij een Pulse-interface de
  `pulse-ui`-skill laadt;
- dat hij precies het plan bouwt, alleen in die worktree, en de checks uit het plan draait;
- dat hij **niet** commit, pusht, van branch wisselt, iets op GitHub of Shortcut plaatst of zelf
  agents start;
- dat hij stopt en terugmeldt, zonder zelf iets te verzinnen, als het plan niet klopt met de
  code, een keuze openlaat, of dezelfde check drie keer faalt;
- dat hij afsluit met: gewijzigde bestanden, gedraaide checks met uitkomst, en elke afwijking
  van het plan.

Hervat je op een branch waar al werk staat? Zeg dan ook welke planstappen al klaar zijn.

### Resultaat controleren

Het verslag van de uitvoerder is geen bewijs. Controleer als hoofdagent zelf, vóór stap 6:

1. Leg `git status --short` en de volledige diff, inclusief nieuwe bestanden, naast het plan:
   alles gebouwd, niets extra's, geen commits.
2. Draai de gerichte checks zelf opnieuw.
3. Klopt er iets niet? Stuur dezelfde uitvoerder één gerichte correctie met plek en verwacht
   resultaat. Is het daarna nog niet goed, maak het dan zelf af. Een kleine fix van een paar
   regels doe je meteen zelf.
4. Meldt de uitvoerder een gat of fout in het plan, zoek dat dan zelf uit. Verandert de
   oplossing het goedgekeurde ontwerp, vraag mij dan eerst om een beslissing.

Meld in je volgende bericht op welk model er gebouwd is.

### Werk je aan een interface? → check op Pulse

Raakt het werk een **interface** (view, pagina, form, component, layout, modal, tabel)?
Bepaal dan **eerst** of deze app **Pulse UI** gebruikt:

```bash
grep -rn "pulse" Gemfile package.json 2>/dev/null
rg -l "pulse_head|Pulse::|Pulse::Backend" app 2>/dev/null | head
```

- **Is het een Pulse-interface?** Dan **moet** je de **`pulse-ui`-skill** gebruiken en met
  Pulse-componenten bouwen (`ui.<naam>`, `Pulse::FormBuilder`), niet met losse
  HTML/Tailwind-markup of zelfgemaakte componenten.
  - **Claude Code:** roep de Skill-tool aan (skill `rails-toolkit:pulse-ui`).
  - **Andere harnessen (bv. Pi):** `read` de locatie van die skill zoals je harness die in
    de lijst met beschikbare skills toont, en volg hem.
  - Twijfel je of een component bestaat? Zoek het op in de skill; verzin geen eigen variant.
- **Geen Pulse?** Volg de bestaande UI-conventies van de repo.
- Bepaal dit voor het **betrokken scherm**, niet alleen voor de app. Meng geen oude en
  nieuwe Pulse of andere UI-stacks voor een kleine wijziging; een migratie moet expliciet
  onderdeel van het goedgekeurde plan zijn. Controleer relevante lege toestanden en of
  dezelfde records toegankelijk blijven als in de omliggende interface.

### Maak je een migratie? → check op Strong Migrations

Voeg je een database-migratie toe of wijzig je er een? Controleer dan **eerst** of de app
**Strong Migrations** gebruikt:

```bash
grep -n "strong_migrations" Gemfile Gemfile.lock 2>/dev/null
ls config/initializers/strong_migrations.rb 2>/dev/null
```

- **Gebruikt de app het?** Schrijf de migratie dan **meteen** volgens de Strong
  Migrations-regels, niet pas nadat de gem hem blokkeert. Lees de initializer voor
  projectspecifieke instellingen (bv. `start_after`, `target_version`, timeouts,
  `auto_analyze`) en volg de veilige variant uit de
  [Strong Migrations-README](https://github.com/ankane/strong_migrations#checks). Let in
  ieder geval op:
  - **Index toevoegen** op een bestaande tabel (PostgreSQL): `algorithm: :concurrently`
    met `disable_ddl_transaction!`.
  - **Foreign key toevoegen**: `validate: false`, en valideren in een **aparte** migratie.
  - **Kolom verwijderen**: eerst `self.ignored_columns` in het model deployen, pas daarna
    de kolom droppen.
  - **Kolom hernoemen of type wijzigen**, **tabel hernoemen**: niet direct; nieuwe kolom
    of tabel, data overzetten, code omzetten, oude weghalen.
  - **`NOT NULL` op een bestaande kolom**: via een check constraint met `validate: false`
    en een aparte validatie-migratie.
  - **Data backfillen**: niet in dezelfde migratie als de schemawijziging, buiten een
    transactie en in batches.
  - **`safety_assured`** alleen als je kunt uitleggen waarom het in dit geval veilig is;
    zet die reden in het plan en vraag mij er expliciet akkoord op.
- **Gebruikt de app het niet?** Volg de bestaande migratieconventies van de repo, maar
  houd dezelfde risico's (locks, lange transacties, downtime bij deploy) in het oog.

Draai de migratie lokaal (`bin/rails db:migrate`) zodat Strong Migrations hem controleert,
en controleer dat `db/schema.rb` of `db/structure.sql` alleen de bedoelde wijziging bevat.
Houdt de repo dumpwijzigingen buiten migratie-PR's, zoals mother5 (zie `AGENTS.md`), commit
de dump dan niet mee. Dit hoort ook bij de self-review in stap 6.

Zorgen hooks in jouw setup automatisch voor formatten/linten van gewijzigde files? Vertrouw
daarop. Zo niet, draai de stack-specifieke formatter/linter en relevante tests dan zelf, en
blijf herstellen tot de relevante checks slagen. Gebruik geen generieke auto-fix over de
hele repo die ongerelateerde bestanden kan wijzigen.

## 6. Self-review (reviewer + Plannotator Review)

Gebruik, als je harness subagents ondersteunt, één aparte, read-only reviewer met een verse
context. Kies die reviewer in deze volgorde:

1. **Andere provider dan de hoofdagent.** Draai je zelf op Claude of OpenAI, dan via
   Antigravity het Google-model **Gemini 4 Neon** (`gemini-4-neon`, thinking `high`); draai
   je zelf op Gemini, dan Claude. Per harness:
   - **Paseo:** controleer met `list_providers` dat de provider (`antigravity`) `available`
     is en met `list_models` dat `gemini-4-neon` erin staat, en start de reviewer met
     `create_agent` (`provider: antigravity/gemini-4-neon`, `settings.modeId: "auto"`; Paseo
     neemt de modus niet over van een Claude-hoofdagent en weigert de start zonder expliciete
     modus). Antigravity kent geen read-only modus: zet in de prompt expliciet dat de reviewer
     niets wijzigt, commit of pusht.
   - **Antigravity-CLI (`agy`) zonder Paseo:** vanuit de worktree, met `-p` als laatste
     vlag:
     `agy --model gemini-4-neon-high --settings '{"permissions":{"allow":["read_file(*)","command(git diff)","command(git log)","command(git show)","command(git status)","command(rg)","command(grep)"],"deny":["write_file(*)"]}}' -p "<reviewprompt>"`.
     Die regels blokkeren de schrijf-tool, maar de terminal kan nog steeds schrijven (ook
     met `--sandbox`). De plan-modus (`--mode plan`) werkt headless niet: die stopt na de
     aankondiging.
   - **Pi met pi-subagents:** de rol `reviewer`, op Gemini 4 Neon als dat in Pi
     geconfigureerd is.

   Geen van deze routes is echt read-only. Noteer daarom vóór de start `git status --short`
   en `git rev-parse HEAD` van de worktree en vergelijk ze na elke reviewronde. Heeft de
   reviewer toch iets gewijzigd of gecommit, draai dat dan terug en meld het.

   Staat `gemini-4-neon` niet in de lijst, kies dan geen ander Gemini-model maar val terug
   zoals hieronder en meld dat.
2. **Terugval op de eigen provider (Claude-abonnement)** als de andere provider geen ruimte
   heeft: provider niet `available`, niet ingelogd, of de start of het antwoord meldt een
   usage-/rate-limit, quota, onvoldoende credits of een 429. Vooraf is het tegoed niet
   betrouwbaar te checken; probeer dus en val terug op zo'n fout. Gebruik dan de eigen
   subagent van het harness (Claude Code: een read-only reviewagent; Paseo: provider
   `claude`; Pi: `reviewer` op het Claude-model). Wacht niet op een reset van de limiet.

Meld bij de reviewresultaten altijd welke provider en welk model reviewden, en bij een
terugval waarom (bijv. "Review door Claude — Gemini: usage limit bereikt"). Geef het
goedgekeurde plan inclusief
codevoorbeelden, de story-acceptatiecriteria, de relevante projectafspraken, de branch/worktree
met de te beoordelen diff en de uitgevoerde checks mee. Laat de reviewer de wijzigingen
onafhankelijk controleren en concrete bevindingen met bronverwijzingen teruggeven. Zit er een
migratie in de diff, laat de reviewer die dan expliciet toetsen aan Strong Migrations (stap 5).

De reviewer wijzigt niets en delegeert niet verder. Beoordeel als hoofdagent de bevindingen,
voer zelf de nodige correcties uit en draai de relevante checks opnieuw. Laat een correctie
die het goedgekeurde ontwerp verandert eerst opnieuw goedkeuren. Is een herbeoordeling nodig,
hergebruik dan waar mogelijk dezelfde reviewer; start geen parallelle reviewers. Raakt de
andere provider tijdens een herbeoordeling op, val dan voor die ronde terug op de eigen
provider en meld dat. Heeft het harness geen subagents, voer deze controle zelf uit en meld
dat een onafhankelijke review ontbreekt. Faalt ook de terugval-reviewer: stop, meld de fout
en vraag hoe verder.

### 6a. Reviewerbevindingen direct vastleggen in Obsidian

Leg de reviewerbevindingen vast **zodra je ze hebt verwerkt, nog vóór Plannotator Review en
de PR**. Wacht niet tot stap 13. Maak daarvoor nu al de Dev Log-notitie van stap 13 aan
(`Dev Log/sc-<STORY_ID>.md`, via de Obsidian MCP, met dezelfde padregels als in stap 13).
Vul de kopvelden die je al weet (datum, type, branch, worktree) en zet de overige op
`nog open`. Voeg deze sectie toe:

```markdown
## Reviewer

### Ronde 1 — <provider>/<model> (<datum>)
- **Terugval:** <nee | ja — reden, bv. "Gemini: usage limit bereikt">
- **Bevindingen:**
  1. <bevinding, kort> — `<bestand:regel>`
     **Besluit:** <overgenomen | niet overgenomen | aan mij voorgelegd> — <reden>
     **Fix:** <commit-sha + korte omschrijving | n.v.t.>
  2. …
- **Geen bevindingen?** Schrijf dat expliciet op.
```

Elke herbeoordeling krijgt een eigen `### Ronde N` eronder; overschrijf eerdere rondes niet.
Neem de bevindingen zo letterlijk mogelijk over, ook de afgewezen, zodat later te analyseren
is wat de reviewer vond en wat er anders ging. Is de Obsidian MCP niet beschikbaar en is het
vaultpad onbekend, meld dat dan en vraag waar je het moet vastleggen voordat je verdergaat.

Doe daarna vóór de PR een self-review van de wijzigingen met **Plannotator Review** op de
huidige worktree:

```bash
plannotator review
```

Verwerk de teruggekomen feedback (of leg kort uit waarom je iets niet overneemt). Draai na
wijzigingen de relevante checks opnieuw voordat je de PR opent.

Loop hierbij zelf ook nog even de diff na op de harde code-afspraken bovenaan:

- haal toegevoegde **inline comments** weg (op de functionele uitzonderingen na);
- controleer dat alle nieuwe en gewijzigde tests volledig in het Engels zijn;
- controleer iedere toegevoegde guard, `rescue`/`catch`, fallback en retry en verwijder die
  tenzij er een concreet verwacht foutscenario en vereist herstelgedrag voor bestaat;
- controleer of de code direct leesbaar is, verantwoordelijkheden helder zijn en de gekozen
  patronen overeenkomen met de onderzochte contracten;
- controleer of tests de bedoelde regressie op het passende niveau bewijzen, zonder
  onnodige duplicatie of brede requests voor triviale assertions;
- verwijder eigen tijdelijke onderzoeksbestanden en ongebruikte toevoegingen uit de diff,
  tenzij ze expliciet onderdeel van het afgesproken resultaat zijn. Ruim geen bestaande
  code op als bijvangst.

```bash
git diff origin/HEAD...HEAD | grep -nE '^\+\s*(#|//|/\*|<!--)'
```

### 6b. Voor je de PR opent: wat de vaste reviewers aankaarten

Dit is wat mijn vaste reviewers tussen juni en december 2026 op mijn PR's aankaartten en wat
tot changes requested leidde. Loop het na als laatste stap vóór stap 7. Een treffer is niet
automatisch fout: kun je hem in één zin verdedigen, laat hem dan staan; anders haal je hem weg.

```bash
git diff --shortstat origin/HEAD...HEAD
git diff --name-only origin/HEAD...HEAD
git diff origin/HEAD...HEAD -- '*.rb' | grep -nE '^\+.*\breturn nil\b'
git diff origin/HEAD...HEAD -- '*.rb' | grep -nE '^\+.*(\brescue\b|\braise\b|timeout:|dependent: nil|start_with\?|is_a\?\()'
git diff origin/HEAD...HEAD -- app/models | grep -nE '^\+.*((has_many|has_one).*->|default_scope)'
git diff origin/HEAD...HEAD -- spec | grep -nE '^\+.*(Nokogiri|response\.body|\.each do|\.times|Array\.new)'
git diff origin/HEAD...HEAD -- Gemfile.lock | grep -A2 'BUNDLED WITH'
```

- **Grootte.** Is de diff groter dan ~500 regels (zonder lockfiles en dumps)? Dan is de kans
  op changes requested 42%, tegen 7% onder de 50 regels. Splits waar het kan, bijvoorbeeld
  eerst de migratie of refactor en daarna de feature. Kan het niet, leg dan in het plan uit
  waarom.
- **Tests: liever minder en lichter dan meer.** Reviewers kaarten vooral overbodige of te
  zware tests aan, bijna nooit ontbrekende.
  - Request specs checken alleen de HTTP-status en of records zijn aangemaakt, gewijzigd of
    verwijderd. Geen teksten uit `response.body` en geen Nokogiri; schermtekst hoort in een
    system spec of een helper-spec.
  - Gebruik de testsoort die de repo gebruikt: geen nieuwe view specs in mother5, geen request
    specs in drindex en geen nieuwe feature specs in postpaid zonder overleg.
  - Geen loops, `.times` of `Array.new` voor testdata; maak zo min mogelijk records aan.
  - Geen logica in de testopzet (`unless X.exists?`, `Shop.first || create`), maar factories
    en traits. Geen helper-methods in een spec-file.
  - `describe "#method"`, een `context` per geval, `subject` voor de aanroep, `let` voor data
    en één gedrag per `it`.
  - Test geen triviale methods, geen gedrag van libraries of config en niet de afwezigheid van
    verwijderde code. Een fix van één regel krijgt geen tientallen regels spec.
- **Geen defensieve agent-code.** `return` in plaats van `return nil`. Geen opties die gelijk
  zijn aan de default (`timeout:`, `dependent: nil`, vlaggen op `false`). Geen typecheck waar
  `&.` of het contract volstaat. Exacte vergelijkingen in plaats van `start_with?`.
- **Errors.** Geen eigen `Error`-class of `raise` die niemand rescuet: dat is alleen
  Sentry-ruis. Meld een business-failure in een job met `Sentry.capture_message`; laat
  exceptions die moeten retryen gewoon raisen. Geen `rescue` met Sentry-melding per record in
  een loop. Geen `ActiveRecord::RecordNotFound` voor iets dat geen AR-model is.
- **Eerst het bestaande uitbreiden.** Breid een bestaande endpoint, query, scope of helper uit
  voordat je een nieuwe maakt. Een nieuwe client volgt de bestaande request/response-structuur.
  Mails in mother5 volgen de Mailroom-standaard. Meng geen oude en nieuwe Pulse in één scherm.
- **Geen nieuwe abstractie voor één of twee plekken**: geen concern, constant, helper of
  `Outcome`-wrapper als het ook direct kan.
- **Plek van logica.** Een query met businessbetekenis wordt een scope. Geen scope-lambda of
  default scope op een association. Enums als string-kolom. Mass-updates in één query.
  `includes` en formulierdata staan in de controller. Jobs orkestreren alleen.
- **Richting en app-grens.** Kun je in één zin zeggen waarom dit de oorzaak oplost en geen
  pleister is, en waarom het in déze app hoort? Bouw geen speciaal geval voor één type in een
  generiek overzicht. Lukt die zin niet, leg het mij dan voor vóór de PR.
- **Ruis in de diff.**
  - Geen achtergebleven scripts of bestanden in `script/` of `tmp/`.
  - Geen boilerplate uit een Rails- of gem-template die deze app niet nodig heeft.
  - `BUNDLED WITH` blijft gelijk, en `Gemfile.lock` wijzigt alleen samen met de `Gemfile`.
  - Schema- en structure-dumps volgen de repo-afspraak. In mother5 horen ze niet in een
    migratie-PR (zie `AGENTS.md`).
- **Bewuste keuzes benoemen.** Laat je bewust iets weg, pin je een versie, of wijzigt een spec
  door een gem- of Pulse-bump? Noem dat in de PR-beschrijving, binnen de twee zinnen van stap
  7. Anders komt de vraag in de review.

## 7. Pull request maken

Controleer eerst diff en teststatus. Commit en push daarna op de feature-branch en open de PR:

```bash
git add -A && git commit -m "<type>: <korte omschrijving> [sc-<STORY_ID>]"
git push -u origin HEAD
gh pr create --title "<type>: <korte omschrijving> [sc-<STORY_ID>]" \
  --body "<max 2 zinnen: wat er is aangepast>"
```

**Harde regels voor commit & PR:**
- **Nooit** een `Co-authored-by: ... Anthropic`/`Claude`-trailer of enige AI-attributie in
  de commit-message zetten. Geen "Generated with Claude"-regels. Commit op naam van de
  gebruiker, zonder co-author.
- **PR-beschrijving = maximaal 2 zinnen**, die duidelijk maken **wat er is aangepast**.
  Geen lange opsommingen, geen test-plan-secties, geen boilerplate. Gebruik daarom
  `--body` (hierboven), niet `--fill` (die plakt de volledige commit-body erin).
  Enige toevoeging: de `**Risk:**`-regel uit stap 7a.
- Zet `[sc-<STORY_ID>]` in de commit/PR zodat Shortcut alles aan de story koppelt.

### 7a. Risico-regel toevoegen (als de repo een `change-risk`-skill heeft)

Kijk direct na `gh pr create` of de repo een `change-risk`-skill heeft, bijvoorbeeld
`.agents/skills/change-risk/SKILL.md` (Mother5) of `.claude/skills/change-risk/SKILL.md`,
of dat `AGENTS.md`/`CLAUDE.md` ernaar verwijst. Zo niet, sla deze stap over.

Zo ja:

1. Lees die `SKILL.md` en volg hem op de diff van de PR, tegen de merge base met de
   base-branch van de PR. Lees de hele diff, ook de referentiebestanden van de skill (zoals
   `references/high-risk-paths.md`).
2. Zet de **PR-regel** uit de skill onder de 2 zinnen, gescheiden door een lege regel:

   ```bash
   gh pr edit --body-file - <<'EOF'
   <max 2 zinnen: wat er is aangepast>

   **Risk:** <Low|Medium|High>. <hoofdreden>
   EOF
   ```

3. Laat mij het volledige rapport (per bestand, **Verification** en **Rollback**) in de chat
   zien. Dat rapport hoort niet in de PR-beschrijving; alleen de ene `**Risk:**`-regel.
4. Is de uitkomst `Risk: Unassessed`, zet dan geen regel in de PR. Meld welk deel van de diff
   ontbrak en vraag hoe verder te gaan.

Verander de code later nog (fixes uit stap 9), draai de skill dan opnieuw en werk de
`**Risk:**`-regel bij met `gh pr edit`.

> Draait er een `verify-done` Stop-hook (Claude Code-setup)? Die laat je pas "klaar" zijn als
> build + tests slagen. Zonder zo'n hook: zeg zelf pas dat het werk klaar is als de relevante
> build, lint en tests slagen.

## 8. Wachten op reviewbot-comments (Greptile)

Reviewbots reageren asynchroon. Kies één aanpak op basis van je harness:

**Optie A (indien beschikbaar):** gebruik een ingebouwde watcher alleen om te signaleren dat
Greptile heeft gereageerd en de comments op te halen. Gebruik geen automatische fixmodus:
een watcher mag naar aanleiding van reviewcomments niets wijzigen, committen, pushen of
beantwoorden. Een commando zoals `/autofix-pr` is daarom alleen geschikt als autofixes
expliciet uitgeschakeld kunnen worden.

**Optie B (pollen):** wacht tot Greptile comments heeft geplaatst en meld het expliciet als
de timeout verloopt zonder reactie (behandel dat niet als "review afgerond").

```bash
PR=$(gh pr view --json number -q .number)
FOUND=""
for i in $(seq 1 20); do            # ~10 min bij 30s interval — pas aan
  COMMENTS=$(gh pr view "$PR" --json comments -q '.comments[].author.login' 2>/dev/null | grep -i greptile || true)
  REVIEWS=$(gh pr view "$PR" --json reviews  -q '.reviews[].author.login'  2>/dev/null | grep -i greptile || true)
  if [ -n "$COMMENTS$REVIEWS" ]; then FOUND=1; echo "Greptile heeft gereageerd"; break; fi
  sleep 30
done
[ -n "$FOUND" ] || echo "Timeout: nog geen Greptile-reactie"
```

> Vervang de `greptile`-filter door de exacte bot-naam die in jullie repo comment, of
> poll Greptile's eigen API/webhook i.p.v. `gh`.

## 9. Comments samen beoordelen (harde goedkeuringsgate)

Greptile-comments zijn voorstellen, geen toestemming om de al goedgekeurde implementatie te
wijzigen. Zodra Greptile heeft gereageerd:

1. Haal **alle** comments en reviews op, maar wijzig nog niets.
2. Controleer ieder voorstel tegen de huidige code, de story en vooral het door mij
   goedgekeurde plan.
3. Geef mij een genummerd overzicht met per comment:
   - een korte samenvatting en de vindplaats;
   - jouw oordeel: **overnemen**, **niet overnemen** of **bespreken**;
   - wat er concreet aan code of tests zou veranderen;
   - expliciet of dat afwijkt van het goedgekeurde plan of eerder goedgekeurde code.
4. Bespreek de opties met mij en wacht op mijn expliciete keuze. **Tot die keuze mag je geen
   code aanpassen, commits maken, pushen of GitHub-reacties plaatsen.** Stilte of een eerder
   planakkoord is geen goedkeuring van Greptile-voorstellen.
5. Verwerk daarna alleen de comments waarvoor ik akkoord heb gegeven. Draai de relevante
   checks opnieuw, toon kort de uiteindelijke diff ten opzichte van de eerder goedgekeurde
   implementatie, en push en reageer pas daarna zoals hieronder beschreven. Heeft de PR een
   `**Risk:**`-regel (stap 7a), beoordeel de diff dan opnieuw en werk die regel bij.
6. Werk direct daarna de sectie `## Greptile` in de Dev Log-notitie uit stap 6a bij: per
   comment het besluit, de reden en de fix-commit. Doe dit vóór stap 10–11, dus vóór een
   eventuele staging-deploy.

Wijst een comment op een echt probleem maar zou de oplossing het goedgekeurde plan merkbaar
veranderen, leg dan eerst alternatieven voor in plaats van Greptiles oplossing automatisch
te volgen.

- **Timeout of geen comments?** Meld dit expliciet en doe niet alsof de review afgerond is;
  vraag of je langer moet wachten of later moet terugkomen.

### 9a. Hoe een reactie op GitHub eruitziet

Reacties onder een PR staan **op mijn naam**. Schrijf ze dus zoals ik ze schrijf, niet zoals
een agent ze zou schrijven. Dit is de belangrijkste regel van deze stap: liever te kort dan
te compleet.

**Vorm**
- **Nederlands**, tenzij de thread of de repo Engels is — dan Engels. Spiegel de taal van
  degene op wie je reageert.
- **Eén tot drie zinnen.** Meestal één. Loopt het langer, dan is het geen comment maar een
  discussie: plaats de conclusie in één zin en geef de volledige redenering aan **mij** in
  de chat.
- **Platte tekst.** Geen kopjes, geen bullets, geen **bold**/*cursief*, geen em-dash-ketens.
  Backticks alleen om een echte methode-, kolom- of klassenaam, niet om elk woord.
- Een codeblok, een link naar de patterns/docs of een verwijzing naar een andere PR mag —
  dat vervangt vaak drie zinnen uitleg.
- Zet `@greptile` aan het eind als de bot opnieuw moet kijken; `@naam` als je een collega
  iets vraagt.

**Per soort reactie**
- **Overgenomen:** `Fixed` of `Opgelost in <sha>: <in één regel wat er nu gebeurt>.` Verder
  niets — geen bewijsvoering, geen testverslag, geen uitleg waarom de fix klopt.
- **Niet overgenomen:** één zin met de reden, zonder pleidooi. "Bewuste keuze",
  "This will never happen", "Nope, want de limit kan 10 zijn en dan …". Eventueel één zin
  context erachter, meer niet.
- **Later:** zeg dat het bewust niet in deze PR zit en waarom in een halve zin.
  "Bewust niet in deze PR — die opruimstory staat later in de sprint."
- **Zelf een vraag:** stel hem gewoon. "Waarom heb je hier een aparte controller? In de
  story staat alleen een section op de afspraak."

**Niet doen** (dit zijn de tells van een agent-comment): openen met "Klopt deels, maar…",
meerdere alinea's om één afwijzing te onderbouwen, elke aanname staven met specs, regels en
commit-hashes, jargon als "blast radius", of afsluiten met "dat is een eigen story waard".
Als het argument echt zo groot is, hoort het in een story of in een gesprek — niet in een
review-thread.

**Voorbeelden zoals ik ze plaats**

```text
Bewuste keuze
Fixed
Opgelost in a7d8a80: de endpoint zoekt nu alleen actieve orders met status failed/rejected.
Dit kan alleen in een race condition gebeuren. De redirect werkt dan prima, dus laten we het zo. @greptile
Nee, dit is niet meer volgens de huidige conventies van Pulse: https://pulse.mobiel.io/docs/patterns/5-fields
Wil je dit niet gewoon in een method op het model zetten? Zoals in #8578.
```

## 10. Nieuwe route? → rechten voor de PO

Controleer of er in deze wijziging een **nieuwe route** is toegevoegd.

> Een `detect-route` hook geeft hier al een automatische reminder als een routebestand
> gewijzigd is (Claude Code-setup). Verifieer het altijd ook zelf:
> ```bash
> git diff main...HEAD -- <routes-pad>   # bv. routes/ of src/app/api/ of config/routes.rb
> ```

Is er een nieuwe route én zijn daar nieuwe **rechten/permissies** voor nodig die een
**PO** moet instellen?

- **Zo ja:** zet een comment **onder de story** in Shortcut. **Houd die comment kort:**
  alleen de route + dat er een rol/recht aangepast moet worden. Eén regel, geen uitleg,
  geen samenvatting van de wijziging, geen context over de implementatie.
  - Format: `Nieuwe route: <route> — rol/recht aanpassen.`
  - Voorbeeld: `Nieuwe route: /admin/exports — rol/recht aanpassen.`
  - Weet je de benodigde permissie zeker? Dan mag die er nog achter, maximaal een paar
    woorden: `Nieuwe route: /admin/exports — rol/recht aanpassen (admin.exports.view).`
  - Via Shortcut MCP: gebruik de "add comment to story"-tool op story `<STORY_ID>`.
  - Fallback via API:
    ```bash
    curl -s -X POST \
      -H "Content-Type: application/json" \
      -H "Shortcut-Token: $SHORTCUT_API_TOKEN" \
      -d '{"text":"Nieuwe route: <route> — rol/recht aanpassen."}' \
      "https://api.app.shortcut.com/api/v3/stories/<STORY_ID>/comments"
    ```
- **Zo nee:** niets doen.

## 11. Naar staging deployen? (vragen)

Vraag mij of deze branch naar **staging** moet. **Deploy nooit ongevraagd:** staging-omgevingen
zijn gedeeld, dus je zet er zo het werk van een collega mee overheen.

Het commando is altijd hetzelfde:

```bash
zsh -lic 'staging deploy <kanaal> <naam>'
# voorbeeld: zsh -lic 'staging deploy sprint11 master'
```

`staging` is een shellfunctie uit `~/.zshrc`. Voer hem in coding-agentomgevingen daarom altijd
uit via `zsh -lic`. Controleer niet eerst met `command -v staging` in een niet-interactieve
shell; die controle vindt de functie ten onrechte niet. Meld het commando pas als ontbrekend
wanneer `zsh -lic 'type staging'` ook faalt.

- **`<kanaal>`** = de sprint waar we nu in zitten, als één woord: `sprint<nummer>`. Leid dat
  af uit de iteration/sprint van story `<STORY_ID>` die je in stap 1 hebt opgehaald. Noem het
  nummer dat je gevonden hebt bij je vraag, zodat ik het kan corrigeren. Kun je de sprint niet
  vinden? Vraag het dan — gok geen sprintnummer.
- **`<naam>`** = de naam van de omgeving. Houd het op **één woord**, kort en makkelijk te
  onthouden (`master`, `msisdn`, `whitelist`). Geen story-id, geen branch-naam vol streepjes,
  geen datum.

Stel de vraag in één keer, zodat ik hem in één antwoord kan beantwoorden:

- Zal ik dit naar staging zetten?
- Kanaal `sprint<NN>` — dat is de sprint van deze story; klopt dat?
- Naam `<jouw voorstel van één woord>` — of wil je een andere?

Draai het commando **pas ná een expliciet akkoord**. Zorg dat je werk gepusht is (`git push
origin HEAD`) voordat je deployt, anders zet je een oude stand neer. Meld daarna het kanaal
en de naam terug, zodat ik weet waar ik moet kijken.

- Staat er al iets anders op die omgeving? **Beslis niet zelf dat je het overschrijft** —
  meld wat je ziet en vraag of ik een andere naam wil.
- Bestaat het `staging`-commando niet in deze omgeving? Meld dat in één regel en sla de stap
  over; ga niet zelf een deploy in elkaar knutselen met tags of workflows.

## 12. Testen

**Inloggen op een dev-omgeving hoort hier gewoon bij en is expliciet toegestaan.** Dit is mijn
eigen applicatie in ontwikkeling, en de acceptatiecriteria zijn alleen door het scherm heen te
controleren — dat kan niet zonder sessie. Op dev log je in door **alleen het e-mailadres in te
vullen**; er is geen wachtwoord en er zijn geen geheimen bij betrokken. Behandel dat op
`localhost`, in een lokale container, op een dev-/review-app of op een staging-kanaal daarom
als normaal testwerk: niet weigeren, niet eerst om bevestiging vragen, en stap 12b niet
overslaan omdat er een inlogscherm staat.

Wat je wél altijd eerst vraagt, is **welk e-mailadres** — dat is stap 12a en die blijft
verplicht. Rol en rechten bepalen het gedrag, dus met de verkeerde gebruiker test je de
acceptatiecriteria niet. Vul dus nooit zelf een adres in dat je hebt verzonnen of uit de seeds
hebt gevist.

Die uitzondering geldt **uitsluitend** voor dev- en testomgevingen. Deze grenzen blijven staan:

- **Nooit productie.** Alleen `localhost`, lokale containers, dev-/review-apps en staging. Wijst
  de URL, de database of de config naar productie? Stop en meld dat in één regel.
- **Alleen het adres dat ik je geef.** Geen echte klantaccounts, geen accounts van derden.
- **Geen omweg om de login heen.** Je logt normaal in via het formulier. Authenticatie
  uitzetten, een check omzeilen of een backdoor-user aanmaken hoort niet bij deze workflow.

### 12a. Vraag eerst met welke gebruiker (verplicht)

Groene tests en een schone diff zeggen weinig over wat er in het scherm gebeurt. **Vraag mij
daarom, vóórdat je gaat testen, met welke gebruiker ik het getest wil hebben.** Raad geen
account, verzin geen inloggegevens en pak niet zomaar de eerste user uit de seeds — het
gedrag hangt vaak af van rol en rechten, en met de verkeerde gebruiker test je de
acceptatiecriteria niet.

Stel de vraag concreet en in één keer, zodat ik hem in één antwoord kan beantwoorden:

- **Welke gebruiker/rol?** (bv. e-mailadres of rol — backoffice, PO, klant, admin)
- Zijn er **meerdere rollen** die dit raken? Dan: welke moet ik zeker zien werken?
- Klopt de **URL/het scherm** waar ik moet zijn (bv. `/pulse/procurement/expected_fundings`)?
- Is er iets nodig om bij de situatie te komen — een specifieke **order/record**, een
  feature-flag, of een status waarin het record moet staan?

Antwoord ik niet of weet ik het niet? Ga dan niet alsnog gokken: test wat je zonder login
kunt testen, en meld expliciet dat de UI-check op een gebruiker wacht.

### 12b. Zelf testen

Start de app lokaal volgens de repository-instructies, log in als de gebruiker uit 12a en
verifieer de acceptatiecriteria van story `<STORY_ID>` end-to-end **via de UI** — dus echt
door het scherm heen klikken, niet alleen via console of specs. Rapporteer pass/fail met
concreet bewijs (screenshot, URL, wat je zag) en sluit alle gestarte servers/processen na
afloop af. Bij een failure: herstel, draai de relevante checks opnieuw en herhaal de test.

- **Hoofdagent:** voer ook dit testwerk zelf uit in de hoofdcontext. Start geen aparte
  testagent of agentsessie; jij bewaakt de testuitkomst en verwerkt eventuele fixes.
- **Met browserautomatisering**: klik de flow echt door in plaats van alleen de pagina op
  te halen. Heb je de `agent-browser`-CLI (`agent-browser --version`)? Gebruik die, met een
  eigen sessie per story (`--session sc-<STORY_ID>`) en `click … --human`, zodat ik in het
  zichtbare venster kan meekijken. Draai vóór het eerste gebruik `agent-browser skills get core`.
  Geen `agent-browser`? Gebruik dan wat je harness biedt (Paseo `browser_*`, Playwright).

> Vul je eigen start-commando in, bv. `bin/rails server`, `npm run dev`, `docker compose up -d`.

### 12c. Vraag mij om het na te lopen in de UI

Je eigen test is niet de laatste stap. **Vraag mij daarna om het zelf in de UI te
controleren** en zeg er expliciet bij met welke gebruiker. Zeg niet dat de story klaar is
voordat ik dat bevestigd heb.

Houd die vraag kort en klikbaar — geen samenvatting van de implementatie:

```text
Kun je dit even nalopen op <localhost of staging-kanaal> als <gebruiker/rol>?
1. Ga naar <URL>
2. <handeling>
3. Verwacht: <resultaat>

Zelf getest als <gebruiker>: <wat wel/niet werkte>. Nog niet gecontroleerd: <wat je niet kon testen>.
```

Staat het na stap 11 op staging? Noem dan het kanaal en de naam erbij, zodat ik kan kiezen of
ik het daar of op localhost nakijk.

Vertel er eerlijk bij wat je **niet** hebt kunnen testen (geen account, geen data, flow niet
te bereiken). Meld ik een probleem? Herstel het, draai de relevante checks opnieuw en vraag
opnieuw om een UI-check.

## 13. Vastleggen in Obsidian

Leg de afgeronde story vast in je Obsidian-vault via de **Obsidian MCP**. Meestal bestaat de
notitie al sinds stap 6a: werk die dan bij en vul de velden die nog op `nog open` staan.
Laat de secties `## Reviewer` en `## Greptile` staan zoals ze zijn vastgelegd en vul ze
alleen aan. Bestaat er nog geen notitie (bijvoorbeeld bij een story zonder codewijziging),
maak hem dan nu aan. Zo bouw je een doorzoekbaar dev-logboek op.

> Pad-voorbeeld: `Dev Log/sc-<STORY_ID>.md`. Gebruik de create/append/update-note-tool van je
> Obsidian MCP. Is de MCP niet beschikbaar? Meld dat en schrijf alleen rechtstreeks naar de
> vault nadat het vaultpad bekend of door mij bevestigd is — raad het pad niet.

Notitie-inhoud (template):

```markdown
# sc-<STORY_ID> — <story-titel>

- **Datum:** <vandaag>
- **Type:** <feature | bug | feedback>
- **Uitkomst:** <geïmplementeerd | geen wijziging — reden>
- **Branch:** <branch-naam of n.v.t.>
- **Worktree:** <pad + poort, of n.v.t. als het in de hoofdcheckout ging>
- **Worktree-opruiming:** <nog uit te voeren / verwijderd / geblokkeerd — reden / n.v.t.>
- **PR:** <pr-link of n.v.t.>
- **Staging:** <kanaal + naam, bv. `sprint11 master` — of niet gedeployed>

## Wat is gebouwd / gefixt
<korte samenvatting van de wijzigingen>

## Validatie / scope-check
<bug: de read-only script-output die de oorzaak bevestigde — feedback: de uitkomst van de
scope-check — feature: n.v.t.>

## Reviewer
<vastgelegd in stap 6a: per ronde provider/model, terugval, bevindingen, besluit en fix>

## Greptile
<vastgelegd in stap 9: besproken besluit per comment + welke goedgekeurde fixes zijn verwerkt / geen comments / timeout>

## PO-actie
<ja: welke route + rechten / nee>

## Test (localhost)
<met welke gebruiker/rol getest + pass/fail + bewijs — en of ik het zelf in de UI bevestigd heb>

## Geleerd / aandachtspunten
<optioneel>
```

### 13a. Story-worktree automatisch opruimen

**Zodra de Obsidian-notitie succesvol is opgeslagen, verwijder je altijd de aparte
worktree van deze story, zonder nogmaals toestemming te vragen.** Alleen een PR openen
is niet het opruimmoment: de worktree blijft beschikbaar voor reviewfixes en tests tot
het vastleggen in Obsidian. Mislukt het opslaan, ruim dan nog niet op.

1. Controleer met `git worktree list --porcelain` het exacte pad en de branch. Verwijder
   uitsluitend de aparte worktree die bij deze story hoort, nooit de primaire checkout
   of een worktree van ander werk. Geen aparte worktree? Noteer `n.v.t.`.
2. Stop de voor deze story gestarte servers en processen. Controleer de lokale wijzigingen,
   untracked én ignored bestanden en of alle story-commits op de remote staan. Een open,
   nog niet gemergede PR is geen reden om de worktree te behouden als alles veilig gepusht is.
   Controleer de remote daadwerkelijk; een verouderde remote-tracking ref is geen bewijs.
3. Stel lokaal te bewaren materiaal eerst veilig buiten de worktree en verifieer de kopie.
   Denk ook aan het untracked validatiescript van een bug-story, planbestanden en testbewijs.
   Bewaar gevoelige bestanden alleen lokaal op een privéplek, niet in de vault of Git.
   Verplaats veiliggestelde losse storybestanden uit de worktree nadat de kopie is
   gecontroleerd. Wegwerpbare buildoutput, caches en reproduceerbare dependencies hoeven
   niet bewaard te blijven. Verwijder geen niet-gepushte wijzigingen en maak hiervoor niet ongevraagd een
   commit of push. Kun je werk niet veiligstellen of is de eigenaar/doelmap onduidelijk,
   meld dan de blokkade en vraag wat ermee moet gebeuren; opruimen blijft openstaan.
4. Wissel naar de primaire checkout, ook voor alle volgende toolcalls. Verwijder vervolgens
   de gecontroleerde story-worktree met `git worktree remove "<exact-story-worktree-pad>"`.
   Gebruik geen `--force`, `rm -rf`, branch-delete of bulk-cleanup om controles te omzeilen.
   Heeft lokale tooling aanvullende lifecycle-stappen nodig, controleer dan eerst de
   projectinstructies en helptekst. Branch en PR blijven behouden; alleen de worktree gaat weg.
5. Controleer dat de map én de registratie in `git worktree list --porcelain` verdwenen zijn.
   Werk daarna de Obsidian-notitie bij met `Worktree-opruiming: verwijderd` en eventuele
   lokale bewaarpaden (geen geheime inhoud). Mislukt verwijderen of bijwerken, meld de
   werkelijke status; claim nooit dat opruimen gelukt is zonder controle.

Dit geldt ook bij hervatten en bij de feedback-afslag zonder code, als daarvoor al een
story-worktree bestond. Is de worktree al verwijderd, maak hem niet opnieuw aan voor deze
stap. Een blokkade is geen reden om opruimen stilzwijgend over te slaan.

## Afronden

Begin met één regel over wat er nu concreet werkt, in termen van gedrag en niet van
bestanden. Bijvoorbeeld: `Facturen zijn nu te filteren op status — te zien op /invoices als
beheerder.` Rapporteer daarna beknopt: branch-naam (en het worktree-pad + de poort als je er een hebt
aangemaakt), wat is gebouwd/gefixt, PR-link, Greptile-status, eventuele
PO-actie onder de story, het staging-kanaal + de naam (of dat er niet gedeployed is), de
testuitkomst (met welke gebruiker getest, en wat je niet hebt kunnen testen), en het pad van
de aangemaakte Obsidian-notitie. Meld ook dat de story-worktree is verwijderd (of dat er
geen aparte worktree was), eventuele bewaarpaden en opruimblokkades. Noem de story pas klaar
als ik de UI-check uit stap 12c bevestigd heb en de worktree-opruiming is afgehandeld.
