![Version](https://img.shields.io/badge/version-2.0.0-blue)

# Fit On The Road

Worktree WSL du site public React 18, TypeScript et Vite de Fit On The Road.
Il doit rester sur le système de fichiers Linux sous `/home/...`.

## Démarrage local

```bash
npm ci
npm run dev
```

## Validations

```bash
npm run test:ci
npm run build
```

`npm run build` génère également les ressources SEO, le pré-rendu et le CSS
critique au moyen du `postbuild` déclaré dans `package.json`.

### Correspondance avec GitHub Actions

Le job `build` de `.github/workflows/ci.yml` utilise `ubuntu-latest`, Node.js
20 et le verrou npm. Ses commandes officielles, dans l'ordre, sont `npm ci`,
`npm run lint`, `npm run test:ci` et `npm run build`. Ces mêmes scripts du
`package.json` sont le point d'entrée local. `lint` possède l'option `--fix`
et le `postbuild` écrit les ressources SEO versionnées : les exécuter dans un
checkout isolé du SHA candidat, puis examiner le diff et les fichiers générés
avant de retenir la preuve. Le pré-rendu utilise un serveur loopback ; aucune
donnée de production, clé API ou variable sensible n'est requise. `SITE_URL`
non sensible doit être relevée si elle est définie. Le résultat attendu est
un code zéro pour les quatre commandes, les tests Vitest/TypeScript réussis
et les ressources de build cohérentes avec les routes déclarées.

Classe **A** pour les contrôles Node/TypeScript/build seulement après leur
réussite sur le SHA exact avec Node 20 et des dépendances verrouillées dans un
environnement Linux équivalent ; **B** si le poste, Node ou une dépendance
diffère ; **C** pour le statut GitHub, les permissions et l'identité du runner
`ubuntu-latest`. La validation PHP du formulaire et la livraison IONOS ne
figurent pas dans ce job : elles sont **D** pour son équivalence, avec leurs
propres contrôles et autorisations. Une exécution locale ne crée aucun statut
GitHub et ne qualifie aucun déploiement.

Conserver dans les preuves du projet la branche, le SHA complet, la base et
l'empreinte du diff, la date, Linux/architecture, versions Node/npm, verrou,
commandes et codes de sortie, résultats lint/test/build, état Git final et
écarts de plateforme. Réutiliser une preuve uniquement si scripts, verrou,
routes, dépendances et environnement qu'elle couvre n'ont pas changé.

Constat local du 26 décembre 2026 sur `20cb8a25e689`, Ubuntu 26.04 WSL2
x86_64 et Node 20.19.4 : `npm ci` échoue au téléchargement Chromium, car le
Playwright verrouillé ne prend pas en charge `ubuntu26.04-x64`. Avec
`PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`, l'installation et le lint réussissent,
ainsi que `npm run test:ci` (12 tests). `npm run build` compile Vite puis
échoue au pré-rendu faute de binaire Chromium. Cette preuve est **B** et ne
qualifie pas le build complet ; le résultat du runner GitHub reste inconnu.

## Configuration et documentation

- Utiliser `.env.example` comme modèle et ne jamais versionner les valeurs
  sensibles.
- `src/shared/routes.config.json` est la source des routes utilisées par le
  sitemap et le pré-rendu.
- Le dossier `docs/` est conservé localement et ne doit pas être ajouté à Git.
- Les règles applicables aux agents sont dans `AGENTS.md` et le contexte machine
  dans `governance.yml`.

La procédure de livraison détaillée reste dans `docs/DEPLOYMENT_GUIDE_V3.md` et
la feuille de route dans `docs/README_V3_ROADMAP.md`. Ces documents décrivent
une méthode et ne constituent jamais une autorisation de déploiement.

## Hébergement et frontière de livraison

Qualification locale du 19 octobre 2026 : les fichiers PHP du contact passent
le lint PHP 8.5.4 ; GET est refusé (405) et OPTIONS répond 204, sans envoi de
mail. Le POST de production et le runtime IONOS restent à qualifier. Tout
autre POST est bloqué
avec 503 avant toute lecture de corps, vérification reCAPTCHA ou appel `mail()`
si `HTTP_HOST` ne correspond pas exactement à `fit-ontheroad.fr` ou
`www.fit-ontheroad.fr`. Cela protège localhost, les previews et les noms
personnalisés ; une évolution des domaines publics doit mettre à jour cette
allowlist et être livrée séparément. Le manifeste de gouvernance décrit les
préconditions, effets et preuves des commandes ; sa validation n'exécute ni
tests, ni build, ni déploiement.

Fit On The Road est hébergé chez **IONOS**. Il ne fait pas partie du périmètre
OVH suivi pour les migrations PHP ou MySQL ; aucune bascule ou livraison OVH ne
doit donc le viser. Une intervention sur le Manager ou l'hébergement IONOS
requiert une demande humaine distincte identifiant précisément l'environnement
et la cible, puis les validations de livraison applicables.

## Historique

- Version 1 : dépôt initial de Clémence Bergon.
- Version 2 et suivantes : dépôt maintenu par Pauline Berg.
- [Audit des 24–26 février 2026](analyses/archive/2026/2026-02-24-audit-fit-on-the-road.md).
