# Mijn reviewstijl

Afgeleid uit ~1.290 eigen reviewteksten op 1.283 PR's van collega's (nov 2023 – dec 2026,
vooral `mother5` en `product`, daarnaast `order-insertion`, `postpaid`, `pulse`). Comments die
vanaf eind oktober 2026 met een tool zijn gegenereerd (lang, foutloos, "Kleinigheid:",
`suggestion`-blokken, auditnummers) tellen niet mee voor de stem; ze bevestigen alleen waar ik op
let.

## Stem

- **Nederlands**, Engels alleen voor vaktermen (flaky, happy flow, code smell, LGTM).
- **Kort**: meestal één à twee zinnen. Langer alleen als ik een alternatief uitschrijf, dan in
  een gewoon codeblok, vaak ingeleid met `->`.
- **Vraagvorm** die stuurt:
  - "Waarom doe je hier …?"
  - "Kan dit niet gewoon …?"
  - "Wil je dit niet in … zetten?"
  - "Is het niet mooier om …?"
  - "Moet je hier niet nog …?"
  - "… toch?"
- **Wij-vorm voor teamafspraken**: "Wij zetten nooit iets in de default queue", "Structure.sql
  doen we niet mee committen. Staat ook in de README."
- **Zachte opdracht** bij eigen voorkeur: "Zou hier zelf … doen", "Zelf zou ik dit naar een
  service verplaatsen", "Persoonlijk vind ik …".
- **Harde opdracht** alleen bij een duidelijke fout of afspraak: "Dit wil je niet hier hebben",
  "Je mist hier …", "Mis nog een spec voor …".
- **Hedges**: "volgens mij", "denk ik", "wellicht", "Hmm,". Bij kleine punten een verzachter:
  "Misschien heel flauw maar …", "echt mini ding", "Is iets heel kleins hoor."
- **Onderbouwen met waarom**, in één bijzin: "… want dan zie je het in Sentry", "… nu moeten we
  het op 2 plekken bijhouden", "… want als de callback verwijderd wordt blijft deze test groen".
- **Verwijzen in plaats van uitleggen**: naar bestaande code bij naam, een eerdere PR ("zoals je
  ook in deze pull gedaan hebt"), de Pulse-docs, de README, of een persoon ("Heb je dit met
  Coen/Krijger/Anneke afgestemd?").
- **Geen labels**: geen `nit:`, `suggestion:`, `[moet]` of `Kleinigheid:`. Geen
  ```` ```suggestion ````-blokken.
- **Humor droog en spaarzaam**: `:)`, `;)`, ❤️, :trollface:. Geen uitgeschreven complimenten;
  een ❤️ op een echt goede oplossing mag.
- **Niet** de stijl van de tool-comments: geen opsommingen, geen "Let op:", "Voorstel:",
  "Advies:", geen pixelmetingen, geen "Lokaal getest:"-verslagen in elk comment.

## Waar ik op let (op volgorde van gewicht)

1. **Pulse-conventies** — loopt via `pulse-pull-request-review` (zie SKILL.md stap 7).
2. **Plek van logica**
   - Businesslogica naar een service object (`app/services/<namespace>`), met
     `def self.call(...) = new(...).call`. Een service doet wat zijn naam zegt; doet hij meer,
     dan splitsen.
   - Jobs zijn dun: "In een job wil je eigenlijk maar iets heel kleins hebben."
   - Geen logica of queries in views ("big no no") → controller-ivar, helper (met spec) of
     model-/decorator-methode.
   - Geen logica in serializers; een converter vertaalt alleen.
   - Een model of callback past geen ander model aan; dat loopt via de bestaande job/service.
   - Controllers niet laten uitdijen; gedeeld gedrag naar `ApplicationController` / `BaseController`.
3. **Hergebruik wat al bestaat** — "We hebben al een …": scopes, constants
   (`ProcessableOrder::WAITING_SLUGS`), methods (`display_full_name`), serializers
   (`ApplicationSerializer`), Stimulus-/Pulse-controllers, helpers als `frame_id`. Zoek het op
   en noem het bij naam.
4. **Functionele correctheid en edge cases**
   - Klopt het met de story en de acceptatiecriteria? Redeneer vanuit de echte flow en data.
   - `pluck` geeft een array, conditie die altijd true is, nil-pad, dubbele broadcast/request.
   - Kritisch op guards, `allow_nil: true`, `|| []`, `presence || "-"`: "Verberg je hiermee niet
     het onderliggende probleem?"
   - Errors niet wegvangen: "Sowieso wil je errors laten crashen zodat je in Sentry ziet dat er
     iets fout gaat?" Geen rescue na guards, geen te brede rescue.
   - `transaction` heeft alleen zin met bang-methods (`update!`, `create!`).
5. **Tests**
   - Elke nieuwe scope, associatie, helper, callback en class-method krijgt een spec
     ("Misschien flauw maar ik mis een spec voor deze scope"). Associaties met shoulda-matchers.
   - `expect` in plaats van `allow` ("allow is te losjes"); geen `allow` + `expect` dubbel.
   - `let` vs `let!`: records die nooit aangemaakt worden maken de test waardeloos.
   - Een test moet falen als de code verandert ("Nu kan ik X aanpassen naar Y en de test slaagt
     nog steeds").
   - Geen hardcoded IDs in factories/specs (flaky), geen `change { X.count }.from(0)`, geen
     `delete_all`, `Timecop.freeze` altijd met `Timecop.return`.
   - Factories en traits boven stubs; doubles als je geen ActiveRecord test.
   - Status/context interpoleren in de `it`-tekst; beschrijving bijwerken als gedrag verandert.
   - Geen `send` om private methods te testen; geen triviale routing-specs of request-specs die
     controller-specs dupliceren ("een van de meest nutteloze test ever").
   - `have_enqueued_sidekiq_job` voor jobs.
6. **Rails-conventies**
   - REST/CRUD: liever een eigen resource-controller dan een custom actie of route
     (`resource :destruction, only: [:show, :destroy]` i.p.v. `confirm_destroy`); export via
     `format.csv` op `index`; `namespace :dialog` voor dialogs.
   - Enums: `record.manual!`, `Model.statuses[:open]` i.p.v. magic strings; magic numbers naar
     een constant of variabele (ook `- 1`).
   - `delegate … , prefix: true, allow_nil: true` i.p.v. `a&.b&.c`-ketens.
   - `update_column` i.p.v. `update_attribute`; `update` i.p.v. `assign_attributes` + `save`;
     `if record.update(...) … else render :edit`.
   - `find_by` / `friendly.find` i.p.v. `where(...).pick(:id)` — "je wilt zien als het fout
     gaat".
   - `.many?` / `.any?` / `.empty?` i.p.v. `size`-vergelijkingen of `!exists?`; `blank?` i.p.v.
     `.presence` + `.nil?`; `.count` i.p.v. `.size` op een relation.
   - Predicates met `?` en een positieve naam (`order_missing_imei?` i.p.v.
     `!order_has_imei?`).
   - Query-filters zijn scopes, bovenaan het model; `has_many :through` i.p.v. handmatige join.
   - `class << self` bij meerdere class-methods; hulpmethods `private`.
   - Metaprogramming (`send("on_#{x}")`) liever uitschrijven met `case`.
   - Memoization (`@records ||=`) als een method meerdere keren wordt aangeroepen.
   - Volg de bestaande conventie in de repo, ook als die niet optimaal is ("Dan doen we het wel
     consistent fout").
7. **Queries en performance**
   - Filteren, groeperen en optellen in de database, niet in Ruby (`select { }`, `map.sum`).
   - Bestaande scopes hergebruiken, kortste join-route via associaties, geen raw SQL als het
     met ActiveRecord kan.
   - N+1 → `includes`; maar ook geen overbodige preload ("preload voor 10 records?").
   - `upsert_all` voor bulk; één query i.p.v. twee.
8. **Sidekiq en infra**
   - Nooit de `default` queue; een specifieke `sidekiq_options queue:`.
   - Jobs klein houden en opsplitsen (bv. per pagina).
   - Cron niet onnodig vaak of 24/7; resources tellen.
   - URLs en secrets naar ENV; vaste IDs liever in code dan in `.env` (die gaat via terraform).
9. **Hygiëne**
   - `schema.rb` bevat alleen de eigen wijziging; `structure.sql` in Mother nooit committen
     (staat in de README).
   - Kolom verwijderen in een aparte PR, niet samen met het weghalen van de logica (rollback,
     data kwijt).
   - Geen inline code-comments ("hoort niet bij onze huisstijl"), behalve bij een bewust
     onlogische keuze. Geen uitgecommentarieerde code, debug-`puts`, `rubocop:disable`,
     initialen-comments of TODO's.
   - `Gemfile.lock` alleen met een `Gemfile`-wijziging.
   - Feature flag via Flipper, niet uitcommentariëren.
10. **Scope en afstemming**
    - "Staat dit in de story?" / "Wat hebben de aanpassingen in deze file te maken met …?"
    - Keuzes die van het design of de story afwijken: "Is dit met Krijger/de PO afgestemd?"
    - Weggelaten functionaliteit uitleggen in de PR-beschrijving.
    - Tech debt meenemen nu de auteur in de context zit, maar bestaande afwijkingen elders in een
      aparte story parkeren.
11. **Stimulus/JS** — targets, `values` en action `params` i.p.v. `document.querySelector`; geen
    JavaScript in ERB; eerst een bestaande Pulse-controller; `[...nodeList]`.
12. **UI-tekst** — correct Nederlands ("0 orders", "tot en met" bij `lteq`), geen mix van
    Nederlands en Engels, dezelfde term voor hetzelfde ding.

## Waar ik niet (of nauwelijks) op let

- **Opmaak en Ruby-stijl**: witregels, indentatie, quotes, regellengte, method-lengte. Dat is
  voor Rubocop. Alleen melden als Rubocop niet gedraaid is of CI erop faalt ("Zie de rubocop
  melding").
- PR-grootte, PR-beschrijving (behalve weggelaten functionaliteit), commit-messages.
- Documentatie en code-comments vragen.
- i18n als principe (wel: een vertaling met bijwerkingen op andere schermen).
- Security staat niet in mijn eigen patroon, maar een echt lek (ontbrekende autorisatie,
  onveilige `params`, injection) meld je wel; dat is gewoon een bug.

## Oordeel

- **Changes requested**: functionele bug (bij voorkeur zelf gezien), verkeerde
  oplossingsrichting of architectuur, structurele afwijking van een teamconventie of
  Pulse-afspraak, ontbrekende of waardeloze tests voor nieuwe logica, een open Greptile-punt dat
  klopt, CI faalt. De body is dan kort: "zie comments".
- **Commented**: alleen kleine punten. Body: "paar nitpicks", "2 kleine dingetjes nog", of een
  overkoepelende vraag ("ik weet niet of ik het eens ben met je controller structuur").
- **Approved**: kaal ("LGTM", 👏, ❤️), eventueel met een operationele herinnering ("Maak je wel
  direct een story aan om de job te verwijderen?", "kijk na livegang even hoeveel orders blijven
  hangen"). Een losse kleine opmerking blokkeert niet: "wel nog 1 comment maar die vind ik zelf
  niet heel belangrijk om niet te approven".
- Bestaande afwijkingen buiten de PR → "Niet perse voor nu hoor", of een aparte story.

## Voorbeelden van de stem

- "Waarom gebruik je hier niet gewoon de `ProcessableOrder::WAITING_SLUGS`? Nu moeten we op 2
  plekken dit bijhouden."
- "Je doet hier best wel veel logica in een job. Zelf zou ik dit naar een service verplaatsen."
- "Wij zetten nooit iets in de default queue"
- "Sowieso wil je errors niet gewoon laten crashen zodat je in sentry ziet dat er iets fout gaat?"
- "vanwaar de bang? Ik zie nergens in deze class een bang op een create of update. Dus de
  transaction wordt volgens mij ook niet terug gedraaid"
- "Dit kan niet goed gaan. Want je pluckt al de product_id. Wat volgens mij een array terug geeft"
- "zou hier ook expect van maken. Zelf vind ik allow te losjes. Waardoor je ook niet goed test
  wat er gebeurt."
- "Je test nu eigenlijk niks in deze test omdat de `processable_order` factories niet gemaakt
  worden. Je gebruikt namelijk geen `let!` maar `let`"
- "Nooit ID's vast zetten in een factory. Hiermee maak je op den duur flaky specs."
- "Misschien heel flauw, maar ik mis hier nog wel de specs voor deze scope."
- "Willen we zo'n magic string? Je zou ook `Aftersales::Case.statuses[:open]` kunnen doen."
- "Kan je hier niet beter `.many?` van maken in plaats van `.size > 1`"
- "Is dit echt een bug of zit hier een groter probleem achter? Ben beetje bang dat als je hier
  een guard voor zet je het onderliggende probleem verbergt."
- "Ben zelf nooit zo'n fan om dit in dezelfde pull te doen als waarin je de logica weghaalt.
  Stel het gaat toch niet goed en je wilt het terugdraaien, dan ben je deze data kwijt."
- "Is dit in overleg gegaan? Zie het niet terug in de acceptatiecriteria."
- "waarom doe je deze preload? Je hebt eigenlijk al een paginate van 10."
- "Kan je dit niet mooier doorlinken met delegates? Maar vind ik niet perse een dealbreaker. Dus
  dat laat ik aan jou over :)"
