## Règles d'exécution des commandes (Terminal)
- **Priorité à la lecture statique** : Lis toujours les fichiers existants (`package.json`, `requirements.txt`, fichiers de config, code source) avant d'envisager une commande terminal.
- **Zéro commande d'exploration** : N'exécute jamais `ls`, `find`, `grep`, `cat` ou `git status` via le terminal. Utilise tes outils internes de recherche de fichiers.
- **Regroupement des commandes** : Si une exécution est indispensable (ex: tests ou build), combine les commandes en une seule ligne (`npm run lint && npm test`) au lieu de les lancer une par une.
- **Validation unique** : Ne lance les tests ou le build qu'une seule fois, à la toute fin de tes modifications, et uniquement sur les fichiers impactés (ex: `npx jest chemin/vers/fichier.test.js`).
