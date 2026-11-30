A correção da Nuvem fica no repositório caixagithub/DevSecOps-Qualidade, no arquivo .github/sonar_unico/angular/action.yml, passo "Install SonarQube Scanner".

O problema

yaml
curl -sSLo sonar-scanner.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.6.2.2472-linux.zip

O pacote -linux traz um JRE 11 embutido. O servidor novo (sonar-github, 12.30) exige Java 17, e por isso o passo "Run SonarQube Scanner to Version 26" quebra com UnsupportedClassVersionError.
