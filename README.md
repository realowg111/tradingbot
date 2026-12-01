# claude-skills

Ma boîte à outils pour Claude : tous les skills, plugins et outils open source installés au fil du temps.
Chaque nouvel outil est ajouté ici, pour être retrouvé à chaque session Claude Code.

## Contenu

| Dossier | À quoi il sert |
|---|---|
| `monteur-ia/` | Kit pour monter ses vidéos avec Claude Code (13 skills : script, montage, shorts, b-roll, audit Instagram, publication…). Voir son README. |
| `trading/hedge_backtest/` | Backtests de stratégies (hedge, or/argent, trend following multi-actifs). |
| `trading/news_filter/` | Filtre de news avec Jev (TypeSafe). |
| `.claude/settings.json` | Plugins activés automatiquement (TypeSafe). |
| `.claude/skills/` | Skills disponibles partout dans ce dépôt. |

## Utiliser les skills sur claude.ai (chat / appli)

Chaque skill de `.claude/skills/` ou `monteur-ia/.claude/skills/` est un dossier avec un `SKILL.md`.
Pour l'avoir sur claude.ai : zipper le dossier du skill, puis le téléverser dans Paramètres → Capacités → Skills.

## Ajouter un outil

1. Vérifier le code (sécurité) avant installation.
2. Skill → `.claude/skills/<nom>/SKILL.md`.
3. Plugin → `.claude/settings.json`.
4. Outil en ligne de commande → ajouter sa commande d'installation dans `setup.sh`.
5. Noter l'outil dans le tableau ci-dessus.

Historique : ces fichiers viennent du dépôt `tradingbot`, renommé en `claude-skills` ; l'ancien bot reste dans l'historique git.
