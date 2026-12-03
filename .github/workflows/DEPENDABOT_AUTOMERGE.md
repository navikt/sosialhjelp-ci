# Automerge av Dependabot-PR-er

Merger Dependabot-PR-er som har grønne sjekker, med
[navikt/automerge-dependabot](https://github.com/navikt/automerge-dependabot).
Mergen gjøres med et token fra en GitHub-app, ikke `GITHUB_TOKEN`, slik at
mergen starter deploy-workflows i repoet.

### Forutsetninger i repoet som bruker workflowen
* GitHub-appen har tilgang til repoet, med rettighetene `contents: write`,
  `pull-requests: write`, `checks: read`, `statuses: read` og `workflows: write`.
  `workflows: write`
* Variabelen `CLIENT_ID` (appens client ID) og secreten `PRIVATE_KEY` (appens private nøkkel)
* Branch protection med påkrevde sjekker, slik at bare PR-er med grønne tester blir merget

### Secrets (påkrevd)
* `CLIENT_ID` Client ID for GitHub-appen
* `PRIVATE_KEY` Privat nøkkel for GitHub-appen

### Inputs (alle valgfrie)
* `semver-filter` Hvilke oppdateringer som merges. Default `patch, minor`
* `minimum-age-of-pr` Antall dager PR-en har vært oppe. Default `2`
* `blackout-periods` Perioder uten merge. Default `Sat,Sun,Dec 24-Jan 5`
* `ignored-dependencies` Avhengigheter som aldri merges, f.eks. `react,react-dom`
* `ignored-versions` Versjoner som aldri merges, f.eks. `eslint@8.0.0,lodash@*`
* `always-allow` Avhengigheter som merges uansett semver-filter, f.eks. `name:aws`
* `merge-method` Default `squash`

`schedule` virker bare i workflowen som kaller, så tidsplanen settes i hvert repo.

Eksempel på bruk:
```yaml
name: Automerge
on:
  schedule:
    - cron: '0 9 * * 1' #mandager kl 09:00
  workflow_dispatch:

jobs:
  automerge:
    permissions: {}
    uses: navikt/sosialhjelp-ci/.github/workflows/dependabot_automerge.yml@main
    secrets:
      CLIENT_ID: ${{ vars.CLIENT_ID }}
      PRIVATE_KEY: ${{ secrets.PRIVATE_KEY }}
```
