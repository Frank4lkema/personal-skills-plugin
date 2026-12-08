---
name: pull-request-review
description: >
  Use when you want a colleague's pull request reviewed the way I review: Rails code checked on
  placement of logic, reuse of existing code, functional correctness and edge cases, test
  quality, Rails conventions, queries, Sidekiq and repo hygiene, measured against the story's
  acceptance criteria — and, when the PR touches UI screens, the Pulse review via
  pulse-pull-request-review on top. Findings are walked through one by one, each with a draft
  comment in my own short Dutch question-style voice, and only posted as one GitHub review after
  explicit approval of the exact texts and the review event. Typically via a
  `pull-request-review <pr-nummer|pr-url|story-id>` command. Triggers on "review deze PR",
  "kijk deze pull na", "doe een review zoals ik".
disable-model-invocation: true
argument-hint: "[pr-nummer | pr-url | story-id]"
---

# Pull Request Review

Review de pull request van een collega zoals ik dat zelf doe: waar ik op let, hoe zwaar ik het
weeg en hoe ik het opschrijf. De maatstaf staat in **[`review-stijl.md`](review-stijl.md)** in
deze map, afgeleid uit drie jaar van mijn eigen reviews. Lees dat bestand volledig voordat je
begint; het is leidend boven je eigen smaak als reviewer.

Bevat de PR UI-schermen, dan draait daarna ook de **Pulse-review** (stap 7). Alle bevindingen
loop ik **één voor één** met je door; pas aan het eind gaat er, na akkoord, één review naar
GitHub.

## Agentindeling

De hoofdagent doet alles zelf: PR en story ophalen, code lezen, reviewen, doorlopen en
plaatsen. Start geen subagents. Alleen als ik om een tweede, onafhankelijke blik vraag gebruik
je één aparte read-only reviewer; die adviseert alleen.

## Niet onderhandelbare regels

- **Read-only richting de PR.** Geen checkout van de PR-branch in mijn werkmap, geen
  codewijzigingen, geen commits of pushes. Lees via `gh` en `git show`. Iets lokaal draaien
  (een spec, een console-query) gebeurt alleen in een aparte worktree en alleen read-only.
- **Nooit zelfstandig op GitHub reageren**: geen review, comment, reaction, approve of
  request-changes. Alleen na expliciet akkoord op de **exacte teksten én het review-event**
  (stap 8).
- **Eén bevinding tegelijk.** Een besluit over de ene bevinding geldt niet voor de volgende.
- **Geen opmaak-nits.** Witregels, indentatie, quotes en andere Ruby-stijl laat je aan Rubocop.
  Alleen als Rubocop niet gedraaid is of CI erop faalt, wordt dat één bevinding ("Zie de
  rubocop melding").
- **Niets verzinnen.** Een vermoeden dat je niet met code, data of een spec kunt onderbouwen,
  is een *Twijfel*, geen bevinding. "We hebben al een …" alleen als je het bestaande ding
  gevonden hebt en bij naam en pad kunt noemen.

## 1. Pull request vinden

Alles achter het command is het argument (`$ARGUMENTS`):

- **PR-URL** of **`#123`**: gebruik die PR (de URL bepaalt ook de repo).
- **`sc-123`** of een **Shortcut-URL**: zoek de PR bij die story:

  ```bash
  gh pr list --state all --limit 100 --search "sc-<STORY_ID>" \
    --json number,title,url,headRefName,state
  ```

  Precies één: gebruik die. Meerdere: toon ze en vraag welke. Geen: meld dat en stop.
- **Kaal getal**: probeer eerst `gh pr view <n>`. Bestaat die PR niet, behandel het als
  story-id.
- **Leeg**: vraag om een PR-nummer of story-id.

Is de PR van mijzelf, meld dat en vraag of ik toch een review wil (dan is stap 8 alleen een
lijst, niets plaatsen).

Meld in één regel welke PR je reviewt (nummer, titel, auteur, branch, open/gemerged).

## 2. Context verzamelen

```bash
gh pr view <PR> --json number,title,body,url,author,headRefName,headRefOid,baseRefName,files,statusCheckRollup
gh pr diff <PR>
git fetch -q origin "pull/<PR>/head"
```

Lees daarnaast:

- **De story.** Haal het Shortcut-id uit branch, titel of body (`sc-<id>`) en haal de story op
  via de `shortcut-toolkit:shortcut-story-api`-skill (`get <id>`). Acceptatiecriteria zijn de
  maatstaf voor scope en correctheid. Geen story gevonden? Meld het en ga door op de
  PR-beschrijving.
- **De gewijzigde bestanden volledig op de PR-head** (`git show FETCH_HEAD:<pad>`), niet alleen
  de hunks. Lees aangeroepen of aanroepende code mee als de wijziging ervan afhangt, en de
  bijbehorende specs.
- **Bestaande code om te hergebruiken.** Zoek bij elke nieuwe method, scope, constant,
  serializer, helper of Stimulus-controller of er al iets vergelijkbaars is
  (`git grep` op de base branch). Dit is een van mijn zwaarste punten; doe het echt.
- **Repo-afspraken**: `README.md`, `CLAUDE.md`/`AGENTS.md` en `.rubocop.yml` van de repo (bv.
  wel of geen `structure.sql`, welke queues er zijn).
- **Bestaande discussie op deze PR**: eerdere comments van mij en de reacties van de auteur,
  en de Greptile-comments.

  ```bash
  gh api "repos/<owner>/<repo>/pulls/<PR>/comments" --paginate
  gh api "repos/<owner>/<repo>/pulls/<PR>/reviews" --paginate
  gh api "repos/<owner>/<repo>/issues/<PR>/comments" --paginate
  ```

  Wat ik al eerder heb gezegd en is opgelost of bewust afgewezen, breng je niet opnieuw. Wat
  Greptile al meldt en nog open staat, zet je onder *Al gemeld door Greptile*; klopt het punt,
  dan telt het wel mee voor het oordeel.
- **CI-status** uit `statusCheckRollup`: falende checks zijn een bevinding.
- **Commits die niet bij de PR horen.** Loop de commitlijst na:

  ```bash
  gh pr view <PR> --json commits --jq '.commits[] | "\(.oid[0:7]) \(.messageHeadline)"'
  ```

  Elke commit hoort bij deze story. Lift er werk mee van een andere story (een ander
  `sc-`-nummer, een merge van een andere featurebranch) of zitten er al gemergede commits in
  van een oude base, dan is dat een **[blokkerend]** punt: dat werk is niet als deel van deze
  PR gereviewd. Noem de commits bij hash en titel.
- **Omvang**, verdeeld over app-code, tests, database en docs:

  ```bash
  gh pr view <PR> --json files --jq '
    def bucket: if test("^(spec|test)/") then "tests" elif test("^db/") then "db"
      elif test("\\.md$|^docs/") then "docs" else "app" end;
    (.files | group_by(.path | bucket)
      | map("\(.[0].path | bucket) +\(map(.additions) | add) −\(map(.deletions) | add)")
      | join(" · ")) + " · \(.files | length) bestanden"'
  ```

  Noem daarnaast in gewone woorden welke twee tot vier gebieden de PR raakt (bv. "orderimport,
  facturatie-job, Pulse-index"). Dat komt bovenaan het rapport.

## 3. Reviewen

Loop de diff door langs de lijst *Waar ik op let* in `review-stijl.md`, in die volgorde van
gewicht. Sla Pulse-conventies hier over als stap 7 draait; die komen daar.

Wat telt als bevinding:

- **Nieuw of gewijzigd** in deze PR en in strijd met een punt uit `review-stijl.md` → bevinding.
- **Ongewijzigd** maar door deze PR fout geworden → bevinding.
- **Al bestaand** en niet aangeraakt → hooguit kort onder *Bestaand, buiten scope*, in mijn
  stijl als "Niet perse voor nu hoor" of een voorstel voor een aparte story.

Controleer bugs waar het kan: lees de data-flow na, kijk wat een method echt teruggeeft, en
draai bij twijfel een spec of read-only console-query in een aparte worktree
(`~/code/<repo>-pr<PR>`, `git worktree add --detach … FETCH_HEAD`). Geen migraties draaien op
de gedeelde database zonder akkoord.

Geef elke bevinding een gewicht:

- **[blokkerend]**: de categorieën onder *Changes requested* in `review-stijl.md`.
- **[klein]**: de rest.

## 4. Concept-comment per bevinding

Schrijf per bevinding het comment zoals ik het zou plaatsen, volgens *Stem* in
`review-stijl.md`:

- Nederlands, één à twee zinnen, bij voorkeur als vraag.
- Noem het bestaande alternatief bij naam (`ProcessableOrder::WAITING_SLUGS`, `frame_id`,
  `Aftersales::Case.statuses[:open]`).
- Het *waarom* in één bijzin.
- Een alternatief alleen als gewoon codeblok, eventueel ingeleid met `->`. Geen
  ```` ```suggestion ````-blok, geen labels, geen opsomming.
- Kleine punten met een verzachter ("Misschien heel flauw maar …").
- Geen AI-attributie, geen verwijzing naar deze skill.

Neem mijn typefouten en spreektaal niet over; wel de korte, directe toon.

## 5. Rapport

Kort en scanbaar:

```text
PR #<n> — <titel> (<auteur>, <branch>)
Omvang: app +58 −35 · tests +316 −95 · 24 bestanden — raakt <gebieden in gewone woorden>
Story: sc-<id> — <titel> | geen story gevonden
CI: groen | faalt: <check>
UI-schermen: ja → Pulse-review volgt na deze ronde | nee

Bevindingen
1. [blokkerend] <bestand:regel> — <wat er mis is, één zin>
2. [klein] <bestand:regel> — …

Al gemeld door Greptile: <alleen als er iets is>
Eerder besproken: <punten die bewust niet opnieuw zijn gemeld>
Twijfel: <alleen als er iets is>
Bestaand, buiten scope: <alleen als er iets is>
Voorlopig oordeel: changes requested | commented | approved — <één zin waarom>
```

Sorteer op gewicht. Geen bevindingen? Zeg dat in één regel.

## 6. Bevindingen één voor één doorlopen

Begin direct na het rapport, zonder te wachten op een verzoek. Per bevinding:

- Eerste regel: `Bevinding <n> van <totaal> · [gewicht] · Advies: <plaatsen / aanpassen / laten
  vallen>`, zodat ik na één regel weet wat je voorstelt.
- Wat er mis is en waar (`bestand:regel`, met de relevante regels code).
- Waarom het volgens mijn stijl een punt is (welk punt uit `review-stijl.md`), en de
  onderbouwing (bestaande code met pad, story, data of spec-uitkomst).
- Het **concept-comment**, letterlijk zoals het geplaatst zou worden.
- Sluit af met de vraag: plaatsen zoals het er staat, aanpassen, of laten vallen?

Ga pas naar de volgende bevinding als ik besloten heb. Pas een tekst aan als ik dat vraag en
toon de nieuwe versie. Noteer per bevinding het besluit en de definitieve tekst; die lijst is de
basis voor stap 8.

## 7. Pulse-review — als de PR UI-schermen raakt

Raakt de PR views, partials, forms, filters, tabellen, dialogs, Pulse-controllers of
Stimulus-koppelingen van Pulse-schermen, start dan na stap 6 de Pulse-review. Bevat de PR
geen UI, sla deze stap over en meld dat in één regel.

De Pulse-review is een eigen skill met `disable-model-invocation`, dus lees en volg hem als
instructie:

1. `../pulse-pull-request-review/SKILL.md` naast deze skill-map, of anders
2. de geïnstalleerde versie onder `~/.claude/plugins/cache/*/story-skills/*/skills/pulse-pull-request-review/SKILL.md`
   (hoogste versie).

Niet te vinden? Meld dat en vraag of ik `/pulse-pull-request-review <PR>` zelf start.

Volg daaruit **stap 2 tot en met 9** (pulse-ui laden, auditen, klikronde, rapport, één voor één
doorlopen, opruimen) voor dezelfde PR; de PR, story en diff heb je al. Sla zijn **stap 10**
over: plaatsen gebeurt hier in stap 8, samen met de rest. Bevindingen die al in deze review
zaten, breng je in de Pulse-ronde niet opnieuw. Schrijf de concept-comments voor
Pulse-bevindingen in dezelfde stem als stap 4; een verwijzing naar de Pulse-docs mag.

## 8. Plaatsen — alleen na akkoord

Toon de volledige review zoals die geplaatst zou worden:

- alle te plaatsen comments met `bestand:regel` en de exacte tekst;
- het **review-event**, afgeleid volgens *Oordeel* in `review-stijl.md`:
  `REQUEST_CHANGES` als er minstens één geaccepteerde [blokkerend] bevinding is, anders
  `COMMENT` bij geaccepteerde kleine punten, en `APPROVE` als er niets (meer) openstaat;
- de review-body in mijn stijl: "zie comments", "paar nitpicks", "2 kleine dingetjes nog", of
  bij approve "LGTM" plus eventueel een operationele herinnering.

Vraag om akkoord op deze exacte inhoud en het event. Plaats pas daarna, als **één review**:

```bash
gh api "repos/<owner>/<repo>/pulls/<PR>/reviews" --input <scratchpad>/review.json
```

met `commit_id` = `headRefOid`, `event`, `body` en per comment `path`, `line`,
`side: "RIGHT"` (bij meerdere regels `start_line`). Een comment op een regel buiten de diff gaat
in de review-body. Verander na het akkoord niets meer aan de tekst. Meld daarna de link naar de
review.

Wil ik niets plaatsen, dan blijft het bij de lijst met besluiten.
