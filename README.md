# Design skills för Codex

- [`website-redesign`](skills/website-redesign/SKILL.md) leder en redesign från varumärkesanalys till testad prototyp.
- [`anti-slop-design`](skills/anti-slop-design/SKILL.md) hjälper Codex att ge nya och befintliga sidor ett uttryck som hör ihop med varumärket.

## Installera och uppdatera

Logga in med ett GitHub-konto som har åtkomst till repot. Följande installerar båda skills för alla dina lokala Codex-projekt.

```bash
DISABLE_TELEMETRY=1 npx skills add erikedhagen/design-skills -a codex -g --skill website-redesign anti-slop-design
DISABLE_TELEMETRY=1 npx skills update -g -y website-redesign anti-slop-design
```

Uppdateringar hämtas när du kör det andra kommandot. Schemalägg det lokalt om du vill att de hämtas automatiskt. [Kommandon för privata repon och uppdatering](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
