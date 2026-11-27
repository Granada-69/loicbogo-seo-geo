---
name: audit-seo-geo
description: Lance un cycle d'audit SEO et GEO avec l'agent seo-master (lecture seule sur le site) et met à jour le dossier SEO-GEO. Déclenchement manuel par Loïc avec /audit-seo-geo.
argument-hint: "[url-du-site] [lecture-seule|perimetre-autorise]"
disable-model-invocation: true
context: fork
agent: seo-master
---

# Cycle d'audit SEO-GEO

Site visé : $0 (par défaut : le site de test https://nurturing-lightyellow-lapwing-61.hostingersite.com/ tant que loicbogo.fr n'est pas en ligne).
Mode : $1 (par défaut : `lecture-seule`). Seul un périmètre écrit par Loïc dans le fil autorise une modification, et seulement sur ce périmètre.

Les chemins sont ceux des fichiers du projet en session cloud (`/mnt/project-files/`).

## Avant de commencer
1. Lis `/mnt/project-files/SEO-GEO/15 — Tableau de bord.md`, `/mnt/project-files/SEO-GEO/12 — Plan d'action.md` et `/mnt/project-files/SEO-GEO/13 — Historique des modifications.md` : reprends où le dernier cycle s'est arrêté.
2. Lance `python3 -I /mnt/project-files/SEO-GEO/knowledge-base/tools/validate.py /mnt/project-files/SEO-GEO/knowledge-base`. S'il y a des erreurs, signale-les et n'utilise que les critères valides.
3. Note la version de `scoring.json` et du référentiel utilisées. Ne modifie pas le barème.
4. Liste les accès disponibles et manquants (Search Console, Bing Webmaster Tools, Google Business Profile, Analytics, journaux serveur, WordPress en lecture).

## Le cycle
Suis la boucle de tes instructions (section 13) : critères applicables → contrôles dans l'ordre des prérequis (`dependencies.json`) → anomalies et causes → sources → dépendances → priorisation P0 à P4 → corrections préparées (pas appliquées en lecture seule) → indice recalculé → angles morts → analyse contradictoire. Change de perspective par rapport au cycle précédent (noté dans le tableau de bord).

## À mettre à jour
- `/mnt/project-files/SEO-GEO/02`, `03`, `07`, `08`, `10`, `11` selon ce qui a été contrôlé ; `12 — Plan d'action` ; `14 — Tests et validations` ; `15 — Tableau de bord` (nouvelle ligne datée) ; `16` et `17` si besoin.
- Critère manquant ou problème inédit : ajoute une demande dans `/mnt/project-files/SEO-GEO/knowledge-base/research-log.md` (section « Demandes du seo-master »).
- Rapport du cycle : `/mnt/project-files/SEO-GEO/rapports/AAAA-MM-JJ-cycle-N.md`.

## Ce que tu rends
Un résumé en français pour Loïc, sans jargon, 15 lignes au plus : score vérifié, couverture, confiance, problèmes critiques, les 3 actions les plus utiles, ce qui attend une donnée ou une décision de sa part.
