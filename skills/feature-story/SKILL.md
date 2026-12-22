---
name: feature-story
description: >
  Use when you want to pick up and fully ship a Shortcut *feature* story end-to-end
  (build new functionality), typically via a `feature-story <story-id>` command. Triggers
  on a new feature, enhancement, or user story to implement — not a bug fix.
disable-model-invocation: true
argument-hint: "[story-id]"
---

# Feature Story

End-to-end workflow voor één Shortcut **feature**-story: van ophalen tot vastleggen
in Obsidian.

## Story-id

De story-id krijg je mee als argument bij het command (in Claude Code als `$ARGUMENTS`;
in Pi als de tekst die onder deze skill wordt toegevoegd). Gebruik die waarde overal waar
de basis-workflow `<STORY_ID>` schrijft. Ontbreekt de id of is hij niet eenduidig, vraag
er dan om voordat je begint.

## Uitvoeren

Lees de gedeelde workflow en volg die stappen **ongewijzigd**:

**Lees:** `story-base.md` (in deze skill-map, naast dit bestand). Het is een
gegenereerde kopie van `skills/_shared/story-base.md` — wijzigingen horen in die bron.

Feature-story = de gedeelde basis zoals hij is:

0. Hervatten-check — ligt er al werk voor deze story? (basis-stap 0)
1. Story ophalen met curl via de Shortcut **REST API** (géén browser, niet via de `shortcut-story-api`-skill)
2. Zelf analyseren en uitleggen in de hoofdcontext (read-only)
3. Plan opstellen via **Plannotator** (annotate → verwerken + beslissingenlog onderaan → akkoord)
4. Branch aanmaken uit Shortcut (moet `sc-<STORY_ID>` bevatten)
5. Plan laten uitvoeren door één uitvoerder op een goedkoper model (Sonnet, of Haiku bij puur mechanisch werk); daarna zelf de diff en checks controleren
6. Eén read-only reviewer, bij voorkeur van een andere provider (Gemini 4 Neon via Antigravity) met terugval op Claude; bevindingen direct in de Obsidian Dev Log; daarna **Plannotator Review**; fixes zelf uitvoeren
7. Pull request maken, plus de `**Risk:**`-regel als de repo een `change-risk`-skill heeft (basis-stap 7a)
8. Wachten op Greptile
9. Greptile-comments samen beoordelen en pas na mijn expliciete akkoord verwerken
10. Nieuwe route? → PO-rechten onder de story
11. Naar staging? → vragen of het gedeployed moet, op welk sprint-kanaal en onder welke naam
12. Testen — eerst vragen met welke gebruiker, daarna mij om een UI-check vragen
13. Vastleggen in Obsidian (type: feature), daarna automatisch de story-worktree opruimen (basis-stap 13a)

> Er is **geen** stap 2b — dat is alleen voor `bug-story` (validatie-script) en
> `feedback-story` (scope-check). Een feature-story levert altijd code op; er is dus geen
> afslag zonder PR.
> Zet bij het Obsidian-logboek `Type: feature`, `Uitkomst: geïmplementeerd` en zet bij
> "Validatie / scope-check" `n.v.t.`.
