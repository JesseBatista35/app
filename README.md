name: CI/CD Workflow
run-name: ${{ github.repository }}_${{ github.ref_name }}_${{ github.run_id }}.${{ github.run_number }}
on:
  workflow_dispatch:
  push:
    branches:
      - main
      - develop
      - staging
    paths-ignore:
      - ".github/**"
  pull_request:
    branches:
      - main
      - develop
      - staging
    paths-ignore:
      - ".github/**"
permissions:
  contents: write
  security-events: write
  packages: read
  actions: read
  issues: write
  pull-requests: write
jobs:
  Generic-Solution:
    name: CI_DES
    uses: caixagithub/DevSecOps-Solutions/.github/workflows/generic-blob-pipelines.yaml@feat-az-cli-downgrade-for-blob
    secrets: inherit
    with:
      NODE_VERSION: 20
      CUSTOM_NPM_SCRIPT: "build:single-spa -- --base-href sibko-pos-venda-mfe-pnc"
      DEPLOY_ENVIRONMENTS: '["DES", "TQS", "PLT", "PRD"]'




name: Quality Assurance Projects Workflow
run-name: ${{ github.repository }}_${{ github.ref_name }}_${{ github.run_id }}.${{ github.run_number }}
on:
  workflow_dispatch:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: write
  security-events: write
  packages: read
  actions: read
  issues: write
jobs:
  Solution-Angular:
    name: QA
    uses: caixagithub/DevSecOps-Solutions/.github/workflows/quality-assurance.yml@main
    secrets: inherit



    name: Call CodeQL workflow
on:
  push:
    branches: ["main", "develop"]
  pull_request:
    branches: ["main", "develop"]
  schedule:
    - cron: "0 1 * * 1"
permissions:
  security-events: write
  packages: read
  actions: read
  contents: read
jobs:
  CodeQL:
    uses: caixagithub/DevSecOps-Solutions/.github/workflows/codeql-pipelines.yaml@main
    secrets: inherit
      
