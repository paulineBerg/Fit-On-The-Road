![Version](https://img.shields.io/badge/version-2.0.0-blue)

# Fit On The Road

Site public React 18, TypeScript et Vite de Fit On The Road.

## Hébergement et protection du formulaire

Le site public est hébergé chez IONOS. Le profil FileZilla déclare une destination SFTP, mais aucune comparaison distante ni livraison n'est autorisée par cette documentation. La garde de `api/contact.php` bloque les POST venant de localhost, des prévisualisations et de tout hôte non public avant reCAPTCHA et `mail()`.

La configuration d'exemple de l'outil existant reste en simulation (`DEPLOY_LIVE=0`) et sans suppression (`DEPLOY_DELETE=0`). Les commandes de livraison décrivent une méthode ; elles n'accordent aucune autorisation de transfert.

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

Les commandes ou procédures de publication documentent une méthode ; elles ne
constituent jamais une autorisation de déploiement.

## Historique

- Version 1 : dépôt initial de Clémence Bergon.
- Version 2 et suivantes : dépôt maintenu par Pauline Berg.
- [Audit des 24–26 février 2026](analyses/archive/2026/2026-02-24-audit-fit-on-the-road.md).
