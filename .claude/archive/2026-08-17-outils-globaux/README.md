# Archive — outillage TWW3 (retirée)

**Ce dossier ne contient plus de copie des scripts depuis le 26/11/2026.**

Les scripts de `~/.claude/tools/tww/` (lecture et édition des `.pack`, surveillance des mods, audit
des héros) sont désormais **versionnés** dans le dépôt privé `agents-ia`, sous `tools/tww/`.
`~/.claude/tools/tww` est une jonction vers ce dossier : tous les chemins qui le citent — hook
SessionStart, skills `fiches-tww3` et `patcher-un-mod`, agent `tww-assets` — fonctionnent sans
changement.

La copie qui vivait ici depuis le 17/08/2026 a été supprimée parce qu'elle se périmait sans
prévenir : au contrôle du 21/09/2026, un fichier était périmé et quatre manquaient. Elle reste dans
l'historique git de ce dépôt.

Pour restaurer l'outillage après une réinstallation, voir le README d'`agents-ia`, section
« Outils TWW3 » : la jonction à recréer et les deux dépendances hors dépôt (ImageMagick et la
`libzstd.dll` de Git).
