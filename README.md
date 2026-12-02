# Passing a single build between GitHub Actions workflows

A release job needs to identify exactly which build it is promoting. This GitHub Skills exercise uses OctoMatch, a React/Vite memory game, to show how a job can download an artifact from the exact workflow run that produced it. It also publishes reports from two different test suites.

~~~mermaid
flowchart LR
    SOURCE[Push to main] --> BUILD[Vite build]
    BUILD --> ART[octomatch artifact]
    ART --> DEV[Dev job lists files]
    BUILD -->|successful workflow completion| PROD[Prod environment job]
    ART -->|download by originating run ID| PROD
    SOURCE --> TESTS[Vitest and Playwright]
    TESTS --> REPORTS[Coverage and browser reports]
~~~

The build workflow uploads `dist` as `octomatch`. Its dev job downloads that artifact into `website`. After the build workflow succeeds, a separate workflow downloads the same name with the triggering run's ID. Both delivery jobs list the files on their runner. The prod environment is named in YAML. Required reviewers depend on settings outside the workflow. [Build workflow](.github/workflows/build-deploy.yml) · [Cross-run download](.github/workflows/deploy-prod.yml)

## Run the application and checks

Use Node.js 24 and npm from the repository root. Start the development server with `npm run dev` after installing the locked dependencies. To reproduce the checks:

~~~sh
npm ci
npm run test:coverage
npx playwright install chromium
npm run test:e2e
npm run build
~~~

On a Linux runner that lacks browser libraries, the workflow installs Chromium with `--with-deps`. Vitest writes coverage under `coverage/`. Playwright starts Vite, exercises the game in Chromium and produces an HTML report. Example checks include the initial 16-card board and the move counter after a pair of flips. [Test workflow](.github/workflows/tests.yml) · [Browser tests](e2e/game.spec.js)

## Results and operating limits

The recorded test run succeeded. A separate build completed and its downstream prod workflow also reported success. These results demonstrate report generation and artifact transfer. Neither deploy step publishes to a hosting service. Test and build workflows run independently, so a failed test does not automatically block artifact promotion. [Tests](https://github.com/Donaldodan/skills-workflow-artifacts/actions/runs/43700420466) · [Build](https://github.com/Donaldodan/skills-workflow-artifacts/actions/runs/43700664705) · [Downstream run](https://github.com/Donaldodan/skills-workflow-artifacts/actions/runs/43700698718)

If a download fails, compare its name with the upload, verify the triggering run ID and check artifact retention. The prod token requests Actions read access. A rerun against an expired artifact needs a new build. For a hosted release, gate promotion on the required tests, deploy the retrieved files and verify the resulting URL. The current reports describe tests, with no runtime metrics or alert routing configured.

Keep the upstream exercise attribution when contributing. Include the build run ID and the downstream download result for changes to artifact handling. [Original exercise](https://github.com/Donaldodan/skills-workflow-artifacts/issues/1) · [MIT license](LICENSE)
