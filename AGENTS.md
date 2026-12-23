## Spécialisation locale — Fit On The Road

- Projet : site public React 18, TypeScript et Vite.
- Sources propres au projet : `README.md` pour l'usage, `governance.yml` pour
  le contexte machine et `package.json` pour les scripts réellement disponibles.
- Validations de référence : `npm run test:ci`, puis `npm run build` lorsque le
  changement touche le comportement ou la livraison statique.
- Les procédures de déploiement documentées décrivent une méthode ; elles
  n'accordent aucune autorisation de publication.
- Le dossier `docs/` est local et ne doit pas être ajouté à Git.


## Sécurité des effets externes

- Fit On The Road est hébergé chez IONOS ; ne pas le viser avec une procédure OVH.
- Aucun déploiement IONOS n'est autorisé par le présent fichier ni par le profil FileZilla.
- `api/contact.php` ne traite un POST que pour `fit-ontheroad.fr` et `www.fit-ontheroad.fr`; les hôtes locaux et de prévisualisation sont refusés avant reCAPTCHA et `mail()`.
- Les exemples de déploiement restent en simulation et sans suppression (`DEPLOY_LIVE=0`, `DEPLOY_DELETE=0`).


<!-- BEGIN MANAGED CENTRAL GUIDE -->
## Gouvernance centrale

Lire le routeur `../pauline-ai-governance/guide-architecture/README.md`, appliquer
`../pauline-ai-governance/guide-architecture/core/00-essentiel.md`, puis charger le
profil, les guides et la checklist sélectionnés. Les règles locales du présent
projet restent applicables et spécialisent le socle sans réduire ses
protections. Si `governance.yml` existe, exécuter le validateur et le résolveur
du socle sans lancer automatiquement les commandes déclarées.

Le workflow, le modèle de tâche et les prompts sont lus directement dans
`../pauline-ai-governance/.ai/README.md`, `../pauline-ai-governance/.ai/TASK_TEMPLATE.md` et
`../pauline-ai-governance/.ai/prompts/` ; ils ne sont pas recopiés dans le projet. Pour toute
modification ou livraison, créer ou mettre à jour `.ai/CURRENT_TASK.md` dans le
présent projet. Ses transmissions terminées vont dans
`.ai/archive/transmissions/YYYY/MM/` du même projet selon la procédure centrale
`../pauline-ai-governance/guide-architecture/core/11-documentation.md`, section
« Archivage des documents source et preuves ».
<!-- END MANAGED CENTRAL GUIDE -->
