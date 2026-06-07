# NEBULA Skills

Bibliothèque de skills Claude partagés de l'équipe NEBULA Tech Lab.
Chaque dossier = un skill (`<slug>/SKILL.md`).

## Installer un skill

```bash
npx degit NEBULA-TECHLAB/nebula-skills/<slug> ~/.claude/skills/<slug>
```

## Catalogue (23)

### 🎤 Pitch Deck
- **Deck Builder (PPTX)** — `npx degit NEBULA-TECHLAB/nebula-skills/deck-builder ~/.claude/skills/deck-builder`
- **Sales Deck** — `npx degit NEBULA-TECHLAB/nebula-skills/sales-deck ~/.claude/skills/sales-deck`
- **Slide Copywriting** — `npx degit NEBULA-TECHLAB/nebula-skills/slide-copy ~/.claude/skills/slide-copy`
- **Marketing Psychology** — `npx degit NEBULA-TECHLAB/nebula-skills/marketing-psychology ~/.claude/skills/marketing-psychology`

### 📄 Proposition technico-commerciale
- **Proposal Builder** — `npx degit NEBULA-TECHLAB/nebula-skills/proposal-builder ~/.claude/skills/proposal-builder`
- **Word Generator (DOCX)** — `npx degit NEBULA-TECHLAB/nebula-skills/docx-generator ~/.claude/skills/docx-generator`
- **Pricing & Packaging** — `npx degit NEBULA-TECHLAB/nebula-skills/pricing-packaging ~/.claude/skills/pricing-packaging`
- **Competitor Battlecard** — `npx degit NEBULA-TECHLAB/nebula-skills/competitor-battlecard ~/.claude/skills/competitor-battlecard`

### 📊 Contrôle de gestion
- **Finance Spreadsheet (XLSX)** — `npx degit NEBULA-TECHLAB/nebula-skills/finance-xlsx ~/.claude/skills/finance-xlsx`
- **Unit Economics** — `npx degit NEBULA-TECHLAB/nebula-skills/unit-economics ~/.claude/skills/unit-economics`
- **Reporting & KPI** — `npx degit NEBULA-TECHLAB/nebula-skills/reporting-kpi ~/.claude/skills/reporting-kpi`

### 📣 Aide au marketing
- **Ad Creative** — `npx degit NEBULA-TECHLAB/nebula-skills/ad-creative ~/.claude/skills/ad-creative`
- **Ads Strategy** — `npx degit NEBULA-TECHLAB/nebula-skills/ads-strategy ~/.claude/skills/ads-strategy`
- **Copywriting** — `npx degit NEBULA-TECHLAB/nebula-skills/copywriting ~/.claude/skills/copywriting`
- **Content Strategy** — `npx degit NEBULA-TECHLAB/nebula-skills/content-strategy ~/.claude/skills/content-strategy`
- **Social Content** — `npx degit NEBULA-TECHLAB/nebula-skills/social-content ~/.claude/skills/social-content`
- **SEO Audit** — `npx degit NEBULA-TECHLAB/nebula-skills/seo-audit ~/.claude/skills/seo-audit`
- **Email Sequences** — `npx degit NEBULA-TECHLAB/nebula-skills/email-sequences ~/.claude/skills/email-sequences`

### 🗂 Aide administratif
- **Document Writer (DOCX)** — `npx degit NEBULA-TECHLAB/nebula-skills/doc-writer ~/.claude/skills/doc-writer`
- **PDF Toolkit** — `npx degit NEBULA-TECHLAB/nebula-skills/pdf-toolkit ~/.claude/skills/pdf-toolkit`
- **Admin Spreadsheet (XLSX)** — `npx degit NEBULA-TECHLAB/nebula-skills/admin-xlsx ~/.claude/skills/admin-xlsx`

### 🧰 Productivité & Dev IA
- **Graphify** — `npx degit NEBULA-TECHLAB/nebula-skills/graphify ~/.claude/skills/graphify`
- **OpenCLI** — `npx degit NEBULA-TECHLAB/nebula-skills/opencli ~/.claude/skills/opencli`

## Ajouter / compléter un skill

1. Crée (ou édite) `<slug>/SKILL.md` avec un frontmatter `name` + `description`.
2. Rédige les instructions, ajoute les ressources si besoin.
3. Commit + push. Le bouton « Installer » du back-office pointe déjà ici.

## Agents

Les agents (assistants autonomes spécialisés) vivent dans `agents/<slug>.md` (un fichier par agent).

### Installer un agent

```bash
mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/NEBULA-TECHLAB/nebula-skills/main/agents/<slug>.md -o ~/.claude/agents/<slug>.md
```

Disponibles : `ui-ux-pro-max`, `frontend-designer`, `code-reviewer`, `senior-backend`.
