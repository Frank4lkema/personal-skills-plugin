# personal-skills-plugin

Persoonlijke agent-skills voor mijn Shortcut-workflow, verpakt als één plugin die
werkt in **Claude Code** én **Pi**. De skills triggeren via slash-commands en volgen
een gedeelde, stap-voor-stap basis-workflow.

## Wat zit erin

| Skill | Command | Wat het doet |
| --- | --- | --- |
| `feature-story` | `/feature-story <story-id>` | Pakt een Shortcut **feature**-story end-to-end op: ophalen → analyseren → plannen → branch → uitvoeren → PR → review → staging → test → vastleggen in Obsidian. |
| `bug-story` | `/bug-story <story-id>` | Zelfde workflow, met **één extra harde gate (stap 2b)**: eerst de oorzaak valideren met een read-only Ruby-script tegen echte data, vóórdat er een plan komt. Dat script wordt weggeschreven als bestand in `script/`, zodat je het zelf opnieuw kunt draaien. |
| `feedback-story` | `/feedback-story <story-id>` | Zelfde workflow, met als gate 2b een **scope-check**: past de melding in klein bestek? Zo niet (of is er geen wijziging nodig), dan eindigt de story zonder code — comment onder de story + Obsidian-notitie. |
| `pull-request-feedback` | `/pull-request-feedback <story-id>` | Vindt zelf de PR bij een Shortcut-story en loopt alle reviewfeedback **één comment tegelijk** samen door. Geen codewijziging zonder besluit en nooit een GitHub-reactie, push of resolve zonder aparte expliciete toestemming. |
| `create-story` | `/create-story <wat er moet gebeuren>` | Maakt in één keer een Shortcut-story van één zin intentie: titel en beschrijving in Annekes stijl (`### Context`, afvinkbare `### Acceptatie`, optioneel `### Technische hints`), en de velden meteen goed (New, Skill Set Backend, Eindbaas Anneke, project Verbeteringen of het Backend-team met de lopende sprint). |
| `uitleg` | `/uitleg <onderwerp>` | Zoekt uit hoe iets in de codebase écht werkt — deze repo **plus de zusterrepo's één map hoger**, inclusief git-historie voor het *waarom* — en legt het in gewone taal uit in een blijvende notitie onder `Codebase/` in Obsidian. Read-only: wijzigt geen code. Staat los van de story-workflow. |
| `onderzoek-story` | `/onderzoek-story <story-id\|url> [extra vragen]` | Werkt een **onderzoekstory** uit zodat je het onderwerp écht snapt: story, comments en gekoppelde stories ophalen → concrete onderzoeksvragen (jij keurt ze goed) → antwoorden zoeken in code, git-historie, read-only data en externe bronnen, elk met bron → één **zelfstandig HTML-rapport** in de huisstijl van `rapport-template.html` (hoe het nu werkt, opties naast elkaar, cijfers, advies, route, open punten) in `Onderzoek/` in Obsidian, met een notitie ernaast. Na jouw akkoord op de exacte tekst: comment met het rapport als bijlage onder de story en vervolgstories via `create-story`, gekoppeld als related. Wijzigt geen code. Staat los van de story-workflow. |
| `create-demo` | `/create-demo <sprint> <gebruiker>` | Bouwt de **sprint review-demo**: haalt de afgeronde stories van die persoon uit de sprint, houdt over wat écht in deze repo landde, clustert dat tot een paar herkenbare onderwerpen en bouwt na jouw akkoord één demopagina (route + controller op een wegwerp-branch `demo/sprint<NN>`) met alle schermen in iframes — geen geklik tijdens de review. |
| `patch-repo` | `/patch-repo [owner/repo …] [--auto]` | Patcht een repo voor **security-updates**: open Dependabot-alerts ophalen → laagst veilige doelversie per package → jij kiest wat er mee moet → per package bumpen, verifiëren en een PR openen. Met `--auto` vervalt die keuze en patcht hij onbewaakt (geen majors, niets forceren) — bedoeld voor een cron-run. Staat los van de story-workflow. |
| `ochtend-rapport` | `/ochtend-rapport [sinds]` | Mijn **dagstart**: haalt de Shortcut-stories op die op mijn naam staan en al mijn open PR's (over alle repo's), laat zien wat er sinds gisteren 16:00 is veranderd (maandag: sinds vrijdag) en zet per PR en story de volgende actie in een geprioriteerde lijst voor vandaag. Per story vergelijkt hij de Shortcut-state met de **live** PR- en deploystatus (gemerged? op staging? live?) en stelt state-wissels voor die alleen na jouw akkoord worden doorgevoerd. Verder read-only: merget of plaatst niets. Staat los van de story-workflow. |
| `poc-pulse` | `/poc-pulse <wat de poc moet laten zien>` | Maakt van **één zin** een snelle, klikbare **POC in Pulse** om via window sharing te laten zien: korte verkenning, echte lokale data, alleen Pulse-componenten, een smoke-check en op verzoek een deploy naar een staging-kanaal. Wegwerpwerk op een `poc/`-branch: geen tests, geen PR. Staat los van de story-workflow. |
| `pulse-pull-request-review` | `/pulse-pull-request-review <pr-nummer\|pr-url\|story-id>` | Reviewt een PR **alleen op de Pulse-elementen**: views, forms, filters, tabellen, dialogs en Stimulus-koppelingen langs de regels en de volledige completion audit van de **`pulse-ui`-skill** (rails-toolkit), vergeleken met het oude scherm en eerdere reviewbeslissingen in de reeks, plus een klikronde door de schermen in een aparte worktree. Per bevinding de bron (regel, oud scherm of klikronde) en aan het eind kandidaat-lessen voor `pulse-ui`. Read-only richting de PR: plaatst alleen na akkoord op de exacte tekst één `COMMENT`-review op GitHub. Staat los van de story-workflow. |
| `pull-request-review` | `/pull-request-review <pr-nummer\|pr-url\|story-id>` | Reviewt de PR van een collega **zoals ik review**: plek van logica, hergebruik van bestaande code, correctheid tegen de story, testkwaliteit, Rails-conventies, queries, Sidekiq en hygiëne, langs mijn stijlprofiel (`review-stijl.md`, afgeleid uit drie jaar eigen reviews). Opmaak laat hij aan Rubocop. Raakt de PR UI-schermen, dan volgt de **Pulse-review** erachteraan. Alle bevindingen loop je **één voor één** door, elk met een concept-comment in mijn eigen korte vraagstijl; pas na akkoord op de exacte teksten en het review-event gaat er één review naar GitHub. Staat los van de story-workflow. |
| `review-analyse` | `/review-analyse [periode \| story-ids]` | Gaat door de **reviewerbevindingen** die de story-workflows in de Obsidian Dev Log vastleggen (`## Reviewer` en `## Greptile`), bundelt terugkerende patronen, vergelijkt de reviewers (Gemini, Codex en Claude) en bespreekt de punten **één voor één** met je om er learnings uit te halen. Elk besluit landt direct in `Review Learnings/<datum>.md`; skills of projectafspraken wijzigt hij alleen na akkoord op de exacte tekst. Staat los van de story-workflow. |

De drie story-skills volgen dezelfde basis, die begint met een **hervatten-check (stap 0)**:
bestaat er al een branch, PR of plan voor deze story, dan stelt de workflow voor om daar
verder te gaan in plaats van bij stap 1. De **bron** van de basis staat in
[`skills/_shared/story-base.md`](skills/_shared/story-base.md); elke skill-map bevat een
**gegenereerde kopie** (`story-base.md`) zodat elke skill self-contained is en ook los
installeerbaar via tools als `npx skills`. De kopieën houd je bij met `npm run sync`.

Na het succesvol vastleggen in Obsidian ruimen de story-workflows automatisch hun aparte
worktree op, zonder extra bevestiging. Lokaal te bewaren bestanden worden eerst veiliggesteld;
branch en PR blijven behouden. Alleen een PR openen triggert het opruimen nog niet.

Alle workflows houden onderzoek, analyse, planning, tests en fixes bij de **hoofdagent**, op
het model dat je in de chat hebt gekozen. In de drie story-workflows bouwt **één uitvoerder op
een goedkoper model** het goedgekeurde plan: standaard Sonnet, Haiku bij puur mechanisch werk
(in Pi de rol `worker`). Het model staat onderaan het plan, dus je kunt het in Plannotator
aanpassen. De hoofdagent controleert daarna zelf de diff en de checks. Een onafhankelijke
review gaat naar **één aparte read-only reviewer**. De story-workflows gebruiken die reviewer
vóór Plannotator Review, bij voorkeur Gemini 4 Neon (via Antigravity) met terugval op Claude, en leggen
de bevindingen direct vast in de Obsidian Dev Log; `/review-analyse` haalt daar learnings uit. De overige workflows krijgen hierdoor geen extra reviewstap.
Zonder subagentondersteuning doet de hoofdagent ook de uitvoering en de review, met de
expliciete melding dat die review niet onafhankelijk is.

De story-workflows hebben ook vaste **communicatieregels**, omdat ze over meerdere sessies
lopen. Elk bericht waarin de agent op je wacht, begint met de stand (`Stap 6 van 13 klaar: …
Volgende: …`) en eindigt met één concrete vraag. Bijvangst komt apart aan het eind en fouten
worden feitelijk gemeld. Na drie mislukte pogingen stopt de agent en benoemt hij de aanname
die waarschijnlijk niet klopt.

De inhoud is **harness-agnostisch** geschreven: waar Claude Code en Pi verschillen
(subagents, hooks, arg-injectie, reviewbot-watcher) kiest de workflow de juiste aanpak op
basis van wat je harness kan. Zo is er één bron voor beide. `allowed-tools` staat bewust
**niet** in de frontmatter — dat veld heeft per harness een ander formaat en zou tools
kunnen uitschakelen; zonder het veld gebruiken beide harnessen hun normale permissies.

```text
skills/
├── _shared/
│   └── story-base.md      ← BRON van de gedeelde workflow (hier bewerken)
├── feature-story/
│   ├── SKILL.md           ← /feature-story <id>
│   └── story-base.md      ← gegenereerde kopie (npm run sync)
├── bug-story/
│   ├── SKILL.md           ← /bug-story <id>
│   └── story-base.md      ← gegenereerde kopie (npm run sync)
├── feedback-story/
│   ├── SKILL.md           ← /feedback-story <id>
│   └── story-base.md      ← gegenereerde kopie (npm run sync)
├── pull-request-feedback/
│   └── SKILL.md           ← /pull-request-feedback <id> (los van de basis)
├── patch-repo/
│   └── SKILL.md           ← /patch-repo [repo …] [--auto] (los van de basis)
├── ochtend-rapport/
│   └── SKILL.md           ← /ochtend-rapport [sinds] (los van de basis)
├── create-story/
│   └── SKILL.md           ← /create-story <intentie> (los van de basis)
├── uitleg/
│   └── SKILL.md           ← /uitleg <onderwerp> (los van de basis)
├── onderzoek-story/
│   ├── SKILL.md           ← /onderzoek-story <id> (los van de basis)
│   └── rapport-template.html ← huisstijl van het HTML-rapport
├── create-demo/
│   └── SKILL.md           ← /create-demo <sprint> <gebruiker> (los van de basis)
├── poc-pulse/
│   └── SKILL.md           ← /poc-pulse <zin> (los van de basis)
├── pulse-pull-request-review/
│   └── SKILL.md           ← /pulse-pull-request-review <pr|story> (los van de basis)
├── pull-request-review/
│   ├── SKILL.md           ← /pull-request-review <pr|story> (los van de basis)
│   └── review-stijl.md    ← mijn reviewstijl: waar ik op let en hoe ik het opschrijf
└── review-analyse/
    └── SKILL.md           ← /review-analyse [periode|story-ids] (los van de basis)
```

## Installeren

### Claude Code

De repo is tegelijk een **plugin-marketplace**. Voeg hem toe en installeer de plugin:

```text
/plugin marketplace add Frank4lkema/personal-skills-plugin
/plugin install story-skills@personal-skills-plugin
```

Herstart daarna Claude Code (of `/plugin` → reload). De commands `/feature-story`,
`/bug-story` en `/pull-request-feedback` zijn dan beschikbaar.

> **Alternatief** — de skills zijn self-contained, dus `npx skills` (zie de
> Cursor-sectie hieronder) werkt ook voor Claude Code, of kopieer handmatig:
> ```bash
> git clone https://github.com/Frank4lkema/personal-skills-plugin.git
> cp -R personal-skills-plugin/skills/feature-story personal-skills-plugin/skills/bug-story ~/.claude/skills/
> ```

### Pi

De repo is ook een Pi-package (zie `package.json` → `pi.skills`). Installeer direct vanaf
GitHub:

```bash
pi install git:github.com/Frank4lkema/personal-skills-plugin
```

Voor lokale ontwikkeling kun je de checkout als tijdelijke package laden:

```bash
pi -e /pad/naar/personal-skills-plugin
```

Pi heeft native skills, dus er is geen compatibiliteits-`Skill`-tool nodig — dezelfde
`skills/`-map wordt geladen.

### Cursor (en andere agents) — via `npx skills`

Cursor ondersteunt de [Agent Skills-standaard](https://cursor.com/docs/skills) native.
De makkelijkste route is de open [`skills`-CLI](https://github.com/vercel-labs/skills):
die detecteert automatisch welke agents je hebt (Cursor, Claude Code, Codex, …), zet één
canonieke kopie neer en symlinkt die naar de skills-map van elke agent:

```bash
npx skills add Frank4lkema/personal-skills-plugin -g
```

Herstart daarna Cursor. De skills zijn op te roepen via `/` in de Agent-chat (zoek op
`feature-story` of `bug-story`).

**Bijwerken** kan met één command; alle geïnstalleerde skills worden dan op de nieuwste
versie uit hun bron-repo gebracht:

```bash
npx skills update
```

> **Noten**
> - Dit werkt omdat elke skill-map self-contained is: de basis-workflow zit als
>   gegenereerde kopie ín de skill-map. Installers zoals `npx skills` nemen namelijk
>   alleen mappen mét een `SKILL.md` mee.
> - Heb je de skills al via Claude Code in `~/.claude/skills/` staan? Cursor leest die
>   map ook (backwards-compatibiliteit) — dubbel installeren is dan niet nodig.

## Updates ontvangen

Hoe nieuwe versies van de skills bij de gebruiker terechtkomen verschilt per harness:

| Harness | Ziet nieuwe versies zelf? | Hoe update je |
| --- | --- | --- |
| **Claude Code** (plugin) | ✅ Ja, na eenmalige toggle | Zet auto-update één keer aan via `/plugin` → `personal-skills-plugin` → **auto-update** (staat voor third-party marketplaces standaard uit). Claude Code checkt daarna na elke sessiestart op de achtergrond en meldt `/reload-plugins` als er iets is bijgewerkt. |
| **Pi** | ❌ Nee | `pi update --all` (of `--extensions`) trekt alle git-packages naar de laatste versie. Werkt zolang je zonder vaste `@ref` installeerde. |
| **Cursor e.a.** (`npx skills`) | ❌ Nee | `npx skills update`. Volledig automatisch? Zet het in een cron-regel (`crontab -e`), bv. dagelijks om 9:00: `0 9 * * * npx -y skills update`. |

Voor maintainers: het versienummer staat op **drie** plekken en die moeten gelijk blijven —
`.claude-plugin/marketplace.json` (hierop detecteert Claude Code updates),
`.claude-plugin/plugin.json` en `package.json` (Pi/npm). **Bump alle drie bij elke
wijziging**, anders zien gebruikers de update niet. `npm run sync` controleert dit en
faalt als ze uiteenlopen.

## Afhankelijkheden

De skills verwijzen naar mijn eigen omgeving. Zonder deze werkt de workflow deels, maar
niet volledig:

- **Shortcut** — API-token in `$SHORTCUT_TOKEN` / `$SHORTCUT_API_TOKEN`; en de
  `shortcut-toolkit:shortcut-story-api`-skill voor het ophalen van stories.
- **Plannotator** — CLI (`plannotator annotate` / `plannotator review`) voor plan-annotatie
  en self-review.
- **Greptile** — reviewbot op de PR's.
- **`rails-toolkit:pulse-ui`** — de Pulse-skill uit de agent-skills; maatstaf voor
  `pulse-pull-request-review` (en daarmee ook voor de UI-ronde van `pull-request-review`).
- **Obsidian MCP** — voor het dev-logboek aan het eind.
- Hooks (formatteren/linten/`verify-done`/route-detectie) draaien in mijn eigen setup en
  zijn geen onderdeel van deze repo.

## Skills aanpassen

- **Gedeelde stappen** (ophalen, plannen, PR, testen, vastleggen) → pas
  `skills/_shared/story-base.md` aan en draai daarna **`npm run sync`** om de kopieën in
  de skill-mappen bij te werken (commit de kopieën mee). Bewerk de kopieën nooit direct —
  ze worden overschreven.
- **Eén skill apart** → pas de betreffende `SKILL.md` aan. De bug-wrapper bevat de
  validatie-gate 2b, de feedback-wrapper de scope-check 2b plus de afslag zonder code.
- **Nieuwe skill erbij** → maak `skills/<naam>/SKILL.md`. Voeg hem alleen toe aan de lijst in
  `scripts/sync-shared.sh` als hij ook een gegenereerde kopie van de story-basis nodig heeft.

Vervang overal `<STORY_ID>` mentaal door het meegegeven argument (`$ARGUMENTS`).
