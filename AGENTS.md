# Guide du dépôt

Répondre en français. Audits en lecture seule, sans commit, push ni déploiement. Corriger et valider localement dans les limites de la demande.

## Repères

- [Installation et versions](README.md#getting-started). Dans `.env.local`, préserver les variables générées par Convex. Ne jamais afficher les secrets.
- Ne pas éditer `convex/_generated/`. Les types locaux peuvent différer de l’API déployée.
- Lire [les contrats de maintenance](docs/maintenance.md) pour les migrations, la rétention et le timer. Consulter aussi [Timer behavior](README.md#timer-behavior) si le timer est concerné.
- Avant de durcir le schéma, inventorier la base cible et tester la migration sur une copie.
- Avant tout audit ou avant de refactoriser le contrôleur, confronter `TODO.md` et les décisions de `plans/README.md` au code. Lire seulement les plans concernés.

## Commandes

- Vérifier la cible de développement avant `pnpm dev`, qui synchronise Convex avant de lancer Next puis à chaque changement du backend.
- `pnpm build` ne déploie rien. Vercel lance `pnpm build:vercel`, qui déploie aussi Convex. Avant tout déploiement autorisé, vérifier la cible, la clé et, pour conserver l’historique, `GAME_RETENTION_PAUSED=true` côté Convex.
- [Commandes](README.md#commands). `pnpm format` réécrit les fichiers et trie les imports. `pnpm lints` inclut le lint UI. Respecter les [règles UI et leurs exceptions](docs/design-rules.md).

## Invariants à préserver

- Convex fait autorité et vérifie les droits et l’adhésion active. Tout membre actif peut inviter, même sans droit de modération. Supprimer la partie ou retirer son créateur exige le jeton admin.
- Route Handlers pour les cookies et la génération de jetons, mutations Convex directes pour les actions de jeu.
- Jetons bruts admin et joueur en cookies HttpOnly. Leurs hashes authentifient le client. Les exclure du stockage navigateur, des journaux et des réponses JSON des Route Handlers. La route d’invitation renvoie son propre jeton en JSON.
- Avant révélation, masquer le vote des autres joueurs (`value`, `emoji`) dans les queries et le préchargement serveur. Comparer les `_id` Convex, car un ancien `playerId` peut être dupliqué.
- Le serveur fixe l’échéance du timer. L’expiration révèle les votes même si `autoReveal` est désactivé. Préserver `timerCompletedAt` et les gardes qui neutralisent les tâches planifiées obsolètes.
- `server-only` protège les modules Next manipulant des secrets. Les helpers purs et le runtime Convex en sont dispensés. Les valeurs `NEXT_PUBLIC_*` sont publiques et lisibles côté serveur.
- Le limiteur en mémoire protège une instance. Passer à un limiteur distribué avant de retirer la barrière d’accès privée.

## Changements et validation

- TypeScript strict, primitives UI existantes, exports nommés lorsque le framework le permet, dictionnaires FR/EN cohérents.
- Justifier un refactor par son gain et son risque. Un score ou la taille d’un composant ne suffit pas. Caractériser les transitions optimistes et le timer avant modification (votes rapides, rollback, mises à jour distantes et droits).
- Avant une PR de code, lancer `pnpm lints`, `pnpm test` et `pnpm build`. Adapter les contrôles aux changements documentaires. Ne pas relancer un contrôle sans nouvelle incertitude.
- Tests Convex en mémoire. Pour les essais interactifs, utiliser une instance de développement et des données jetables. Valider les changements de synchronisation entre deux navigateurs. Signaler tout contrôle restant.
- Terminer le travail local autorisé et ses vérifications. Rapporter résultat, contrôles et limites. Décrire les PR par le problème et le comportement obtenu.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
