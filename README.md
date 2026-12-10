# Agent de cumpărături cu Claude Code

Agenți simpli construiți cu [Claude Code](https://code.claude.com), pe Windows: fac lista de cumpărături din ce e în frigider și pun produsele în coșul de pe freshful.ro.

## Ce conține

| Fișier | Ce face |
|---|---|
| `frigider.md` | Ce am în frigider și ce vreau să am mereu |
| `frigider-poze/` | Poze cu frigiderul (opțional; au prioritate dacă sunt mai noi decât `frigider.md`) |
| `.claude/agents/lista-cumparaturi.md` | Calculează ce lipsește și face lista de cumpărături (opțional cu comparație de prețuri) |
| `.claude/agents/freshful-cos.md` | Pune lista în coș pe freshful.ro prin browser. **Nu plasează comanda și nu plătește.** |
| `.claude/commands/cumparaturi.md` | Comanda `/cumparaturi`: listă → confirmare → coș |
| `liste/` | Listele generate (nu intră în git) |

## Cerințe
- Claude Code (`irm https://claude.ai/install.ps1 | iex`) și un cont Claude Pro/Max/Team/Enterprise
- Node.js LTS (pentru browserul Playwright)
- Serverul MCP Playwright:
  ```powershell
  claude mcp add playwright -- cmd /c npx @playwright/mcp@latest
  ```

## Pornire
```powershell
cd <folderul proiectului>
claude
```
- `/mcp`: verifici că `playwright` e conectat
- `/cumparaturi`: pornești fluxul de cumpărături

## Principiu
Agentul pregătește, omul decide. Plățile, parolele și confirmarea comenzii rămân la om.
