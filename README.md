name: "Running Analysing Sonar"
description: 'Executando a análise do sonar'
inputs:
  SONAR_HOST_URL:
    description: 'URL do SonarQube'
    required: true
  SONAR_TOKEN:
    description: 'Token do SonarQube'
    required: true
  SONAR_HOST_URL_26:
    description: 'URL do SonarQube'
    required: false
  SONAR_TOKEN_26:
    description: 'Token do SonarQube'
    required: false
  PROJECTKEY:
    description: 'Nome do repositorio'
    required: false
    default: '${{ github.event.repository.name }}'
  PROJECTNAME:
    description: 'Nome do repositorio'
    required: false
    default: '${{ github.event.repository.name }}'
  NODE_VERSION:
    required: false
    default: '20.x'
  NG_GOAL:
    descrtiption: 'Goal de Compilação Angular'
    required: false
    default: 'ng build'
  NG_TEST:
    descrtiption: 'Goal de teste Angular'
    required: false
    default: 'npm test'
  REPOSITORY_ARTIFACTS_APP:
    description: 'Informa de onde serão resolvidos os pacotes usados na analise de qualidade'
    required: false

runs:
  using: "composite"
  steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Setup Chrome
      run: |
        curl -fSsL https://dl.google.com/linux/linux_signing_key.pub | gpg --dearmor | sudo tee /usr/share/keyrings/google-chrome.gpg > /dev/null
        echo deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] http://dl.google.com/linux/chrome/deb/ stable main | sudo tee /etc/apt/sources.list.d/google-chrome.list
        sudo apt update
        sudo apt install -y google-chrome-stable
      shell: bash

    - name: Add Mozilla PPA
      run: |
        sudo add-apt-repository -y ppa:mozillateam/ppa
        sudo apt update
      shell: bash

    - name: Pin Firefox to Mozilla PPA
      run: |
        echo '
        Package: firefox*
        Pin: release o=LP-PPA-mozillateam
        Pin-Priority: 501
        ' | sudo tee /etc/apt/preferences.d/mozilla-firefox
      shell: bash

    - name: Install Firefox
      run: sudo apt install -y firefox
      shell: bash

    - name: Set up JDK 21
      uses: actions/setup-java@v3
      with:
        distribution: 'temurin'
        java-version: '21'

    - name: Install Node.js ${{ inputs.NODE_VERSION }}
      uses: actions/setup-node@v2
      with:
        node-version: ${{ inputs.NODE_VERSION }}

    - name: Cache SonarQube Scanner
      uses: actions/cache@v4
      with:
        path: ~/.sonar/cache
        key: ${{ runner.os }}-sonar-${{ hashFiles('sonar-project.properties', 'package-lock.json', 'yarn.lock', 'pnpm-lock.yaml') }}
        restore-keys: |
          ${{ runner.os }}-sonar-

    - name: Install SonarQube Scanner
      run: |
        curl -sSLo sonar-scanner.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.6.2.2472-linux.zip
        unzip -q sonar-scanner.zip -d $HOME/.sonar
        echo "$HOME/.sonar/sonar-scanner-4.6.2.2472-linux/bin" >> $GITHUB_PATH
      shell: bash

    - name: Node Nexus Config
      if: ${{ inputs.REPOSITORY_ARTIFACTS_APP == 'NEXUS' }}
      uses: caixagithub/DevSecOps-Actions/.github/chaintools/nodejs/setup@main
      with:
        node_version: ${{ inputs.NODE_VERSION }}

    - name: Install dependencies
      run: npm install
      shell: bash

    - name: Install Angular CLI
      run: npm install -g install @angular/cli
      shell: bash

    - name: Build application
      run: ${{ inputs.NG_GOAL }}
      shell: bash

    - name: Test application
      run: ${{ inputs.NG_TEST }}
      shell: bash

    - name: 'Run SonarQube Scanner to Version 26'
      if: ${{ inputs.SONAR_HOST_URL_26 != '' }}
      continue-on-error: true
      env:
        SONAR_HOST_URL: ${{ inputs.SONAR_HOST_URL_26 }}
        SONAR_TOKEN: ${{ inputs.SONAR_TOKEN_26 }}
        PROJECTKEY: ${{ inputs.PROJECTKEY }}
        PROJECTNAME: ${{ inputs.PROJECTNAME }}
      run: |
        sonar-scanner -X \
        -Dproject.settings=NONE \
        -Dsonar.projectKey=$PROJECTKEY \
        -Dsonar.projectName=$PROJECTNAME \
        -Dsonar.sourceEncoding=UTF-8 \
        -Dsonar.sources=. \
        -Dsonar.host.url=$SONAR_HOST_URL \
        -Dsonar.login=$SONAR_TOKEN \
        -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
        -Dsonar.qualitygate.wait=false \
        -Dsonar.verbose=false \
        -Dsonar.branch.name=${{ env.branch_name }}
      shell: bash

    - name: 'Run SonarQube Scanner'
      continue-on-error: false
      env:
        SONAR_HOST_URL: ${{ inputs.SONAR_HOST_URL }}
        SONAR_TOKEN: ${{ inputs.SONAR_TOKEN }}
        PROJECTKEY: ${{ inputs.PROJECTKEY }}
        PROJECTNAME: ${{ inputs.PROJECTNAME }}
      run: |
        sonar-scanner -X \
        -Dproject.settings=NONE \
        -Dsonar.projectKey=$PROJECTKEY \
        -Dsonar.projectName=$PROJECTNAME \
        -Dsonar.sourceEncoding=UTF-8 \
        -Dsonar.sources=. \
        -Dsonar.host.url=$SONAR_HOST_URL \
        -Dsonar.login=$SONAR_TOKEN \
        -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
        -Dsonar.qualitygate.wait=true \
        -Dsonar.verbose=true \
        -Dsonar.branch.name=${{ env.branch_name }}
      shell: bash
