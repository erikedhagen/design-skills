# Design skills för Claude och Codex

- [`website-redesign`](skills/website-redesign/SKILL.md) leder en redesign från varumärkesanalys till testad prototyp.
- [`anti-slop-design`](skills/anti-slop-design/SKILL.md) hjälper Codex att ge nya och befintliga sidor ett uttryck som hör ihop med varumärket.

## Claude

Öppna **Customize → Plugins → Add marketplace**. Lägg till `erikedhagen/design-skills` och installera **Design Skills** från `erik-skills`. [Claude Help Center](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)

```bash
claude plugin marketplace add erikedhagen/design-skills
claude plugin install design-skills@erik-skills
```

## Codex

Följande installerar båda skills för alla dina lokala Codex-projekt.

```bash
DISABLE_TELEMETRY=1 npx skills add erikedhagen/design-skills -a codex -g --skill website-redesign anti-slop-design
DISABLE_TELEMETRY=1 npx skills update -g -y website-redesign anti-slop-design
```

Uppdateringar hämtas när du kör det andra kommandot. Schemalägg det lokalt om du vill att de hämtas automatiskt. [Dokumentation för `npx skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
