# Loïc Bogo — fichiers du projet

Loïc Bogo, photographe et vidéaste d'entreprise, région lyonnaise. Cible : les PME de Lyon et de sa région. Les instructions du projet (claude.ai) restent la règle principale ; ce fichier les complète et ne les remplace pas.

## Références qui font foi
- `/mnt/project-files/fondations/Document mère – Loïc Bogo.md` : positionnement (en cas de doute, il fait foi).
- `/mnt/project-files/offres/Offres et prix.md` : formules et prix. Ne jamais inventer un prix : s'il manque, le demander à Loïc.
- `/mnt/project-files/site-web/Textes du site – v2.md` et `/mnt/project-files/site-web/wordpress/` : site en construction (thème, contenus, rapports de contrôle).
- `/mnt/project-files/identite/DA Loïc Bogo 2.0.html` : direction artistique.

## Règles permanentes
- Chaque contenu se relie à un des 3 besoins du client : se faire connaître, se faire comprendre, inspirer confiance.
- Ton : vouvoiement chaleureux, phrases courtes, mots simples, exemples concrets, pas de jargon, l'humain au centre.
- Olympe Unit : l'équipe de confiance réunie pour les gros projets. Ne jamais nommer ses membres.
- Ne jamais inventer de chiffres, de clients, d'avis ou de témoignages.

## Système SEO et GEO (installé le 27/11/2026)
- Configuration dans le dépôt GitHub `loicbogo-seo-geo` (chargé par chaque nouveau fil). Agents : `.claude/agents/seo-master.md` (audits, indice interne sur 100, plan d'action) et `.claude/agents/knowledge-builder.md` (référentiel de connaissances).
- Commande : `/audit-seo-geo [url] [lecture-seule|perimetre-autorise]` (`.claude/skills/audit-seo-geo/`).
- Mémoire : `/mnt/project-files/SEO-GEO/` (00 à 17 pour loicbogo.fr, `knowledge-base/` pour le référentiel universel). Lire `/mnt/project-files/SEO-GEO/README.md` avant tout travail SEO.
- **Lecture seule sur le site** (test et loicbogo.fr) tant que Loïc n'a pas autorisé un périmètre précis. Toujours une validation spécifique avant : suppression de page, changement d'URL en masse, règles d'indexation, autorisations des robots d'entraînement IA, publication externe.
- Les agents ne modifient jamais seuls leurs instructions, objectifs, règles de sécurité, autorisations ni le barème : propositions dans `/mnt/project-files/SEO-GEO/gouvernance/propositions/`, validation par Loïc, puis commit dans ce dépôt (copie de la version précédente dans `gouvernance/versions/`).
- Les agents futurs (audit, optimisation, contradicteur, surveillance) sont dans `/mnt/project-files/SEO-GEO/agents-futurs/`, inactifs.
- L'indice 99/100 est un indice interne de maturité : il ne garantit aucun classement ni aucune citation par une IA.
- Avant de valider le référentiel : `python3 -I /mnt/project-files/SEO-GEO/knowledge-base/tools/validate.py /mnt/project-files/SEO-GEO/knowledge-base`.
