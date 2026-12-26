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

Le contrat local `governance.yml` 2.24.0 couvre les checkouts de développement
et les références du dépôt GitHub public. Il classe le formulaire de contact
comme surface traitant des données personnelles et le projet en risque R3.
La fusion Git n'effectue aucune livraison IONOS ; les commandes et autorisations
de production restent distinctes.

Fit On The Road est hébergé chez **IONOS**. Il ne fait pas partie du périmètre
OVH suivi pour les migrations PHP ou MySQL ; aucune bascule ou livraison OVH ne
doit donc le viser. Une intervention sur le Manager ou l'hébergement IONOS
requiert une demande humaine distincte identifiant précisément l'environnement
et la cible, puis les validations de livraison applicables.

## Historique

- Version 1 : dépôt initial de Clémence Bergon.
- Version 2 et suivantes : dépôt maintenu par Pauline Berg.
- [Audit des 24–26 février 2026](analyses/archive/2026/2026-02-24-audit-fit-on-the-road.md).
