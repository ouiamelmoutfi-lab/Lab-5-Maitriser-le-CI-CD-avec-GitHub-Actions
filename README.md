# Lab 5 — Maîtriser le CI/CD avec GitHub Actions : Du Code au Déploiement

Réalisation complète du Lab 5 à partir des consignes originales : API Express (`/` et `/health`), tests Jest/Supertest, workflow GitHub Actions en 3 jobs (`build` → `test` → `deploy`), artefacts (`build-info`), secret `DEPLOY_TOKEN`, échec volontaire et correction.

## Résultats et captures

**Figure 01 — Application Express et tests Jest locaux.** Installation de `express`, `jest` et `supertest` et exécution réussie des tests.

![Application et tests locaux](captures/01-app-et-tests-locaux.png)

**Figure 02 — Dépôt GitHub et secret `DEPLOY_TOKEN`.** Création du dépôt et ajout du secret chiffré dans GitHub Actions.

![Dépôt et secret](captures/02-repo-et-secret.png)

**Figure 03 — Pipeline CI/CD complet (succès).** Exécution des 3 jobs `build`, `test` et `deploy` (run `51985792228`).

![Pipeline succès](captures/03-pipeline-succes.png)

**Figure 04 — Échec volontaire sur `/health` (`KO`).** Le job `test` échoue et bloque le job `deploy` (`skipped`, run `51985956013`).

![Échec volontaire](captures/04-pipeline-echec-volontaire.png)

**Figure 05 — Correction et retour au vert.** Retour de `/health` à `OK` et validation complète du pipeline (run `51986081709`).

![Correction et retour au vert](captures/05-pipeline-corrige-vert.png)

## Exécution

```bash
npm install
npm test
npm start
```

## Runs GitHub Actions

- Succès initial : https://github.com/ouiamelmoutfi-lab/Lab-5-Maitriser-le-CI-CD-avec-GitHub-Actions/actions/runs/51985792228
- Échec volontaire : https://github.com/ouiamelmoutfi-lab/Lab-5-Maitriser-le-CI-CD-avec-GitHub-Actions/actions/runs/51985956013
- Retour au vert : https://github.com/ouiamelmoutfi-lab/Lab-5-Maitriser-le-CI-CD-avec-GitHub-Actions/actions/runs/51986081709

## Captures GitHub réelles

**Figure 06 — Page principale du dépôt GitHub.** Dépôt `Lab-5-Maitriser-le-CI-CD-avec-GitHub-Actions` avec `.github/workflows/ci.yml`, `app.js` et `tests/`.

![Dépôt GitHub Lab 5](captures/06-github-repo.png)

**Figure 07 — Onglet GitHub Actions.** Historique des exécutions montrant le succès initial, l'échec volontaire et le retour au vert.

![Onglet Actions Lab 5](captures/07-github-actions.png)

**Figure 08 — Run en échec volontaire (`51985956013`).** Le job `test` échoue et le job `deploy` est ignoré (`skipped`).

![Run échec Lab 5](captures/08-github-run-fail.png)

**Figure 09 — Run réussi après correction (`51986081709`).** Les 3 jobs `build`, `test` et `deploy` passent au vert avec l'artefact `build-info`.

![Run succès Lab 5](captures/09-github-run-success.png)
