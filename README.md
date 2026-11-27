# loicbogo-seo-geo

Configuration du système d'agents SEO et GEO de Loïc Bogo pour Claude Code.

- `.claude/agents/seo-master.md` : agent maître (audits, indice interne de maturité sur 100, plan d'action).
- `.claude/agents/knowledge-builder.md` : construit le référentiel de connaissances.
- `.claude/skills/audit-seo-geo/` : commande `/audit-seo-geo [url] [mode]`.
- `CLAUDE.md` : règles permanentes.

Les données (référentiel, audits, rapports, gouvernance) ne sont pas ici : elles vivent dans les fichiers du projet Claude, dossier `SEO-GEO/` (`/mnt/project-files/SEO-GEO/` en session cloud).

Toute modification des agents passe par une proposition validée par Loïc (voir `SEO-GEO/gouvernance/README.md`).
