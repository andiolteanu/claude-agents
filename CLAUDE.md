# Agent de cumpărături

Proiect personal (Windows, Claude Code) care face lista de cumpărături din ce am în frigider și pune produsele în coșul de pe freshful.ro. Lucrează în limba română.

## Flux
`/cumparaturi` → agentul `lista-cumparaturi` face lista → o confirm eu → agentul `freshful-cos` umple coșul → îmi arată rezumatul.

## Fișiere
- `frigider.md`: ce am acum și ce vreau să am mereu (sursa principală pentru listă)
- `frigider-poze/`: poze cu frigiderul; dacă sunt mai noi decât `frigider.md`, au prioritate
- `liste/`: listele generate (`lista-AAAA-LL-ZZ.md`), nu intră în git
- `.claude/agents/lista-cumparaturi.md`, `.claude/agents/freshful-cos.md`: agenții
- `.claude/commands/cumparaturi.md`: comanda `/cumparaturi`
- `browser-profil/`: profilul browserului Playwright cu sesiunea de login Freshful; **nu se publică niciodată**

## Reguli
- Agentul pregătește, omul decide: nu se plasează comenzi, nu se plătește, nu se introduc parole sau date personale.
- Dacă Freshful cere login, te oprești și aștepți să mă loghez eu în browser.
- Nu adăuga în git `browser-profil/`, `.playwright-mcp/`, `liste/` sau `rapoarte/` (sunt în `.gitignore`).
