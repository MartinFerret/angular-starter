# StarterAngularTemplate

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.0.1.

## Prettier

Sur Intellij, aller dans File -> Settings -> Languages & Frameworks -> Javascript -> Prettier, puis cocher "Manual Prettier configuration".
Ensuite dans "Prettier Package" sélectionner dans node_modules le dossier de prettier tel que "~\<adresse dossier>\<nom du projet>\node_modules\prettier", et enfin cocher "Run on save", et puis "OK"/"Apply".

## ESLint

Sur Intellij, aller dans File -> Settings -> Languages & Frameworks -> Javascript -> Code Quality Tools -> ESLint, puis cocher "Automatic ESLint configuration" et "Run ESLint --fix on save", et puis "OK"/"Apply".

## CI

La CI fait tourner 7 jobs : build de l'application, eslint, tests karma et tests playwright, sonarQube, OSV scanner, et chromatic.  
Il y a plusieurs variables qui peuvent être amenées à être changées, dans le .gitlab-ci.yml et dans les Settings sur GitLab directement.
Dans .gitlab-ci.yml, les variables sont :  
- ANGULAR_CLI_VERSION pour la version d'Angular utilisée lors de l'installation, la version actuelle est la 18.0.1  
- PLAYWRIGHT_IMAGE pour l'image utilisée des tests playwright : mcr.microsoft.com/playwright:v1.44.1-jammy maintenant  
- BUILD_ENV pour l'environnement de build de l'application  

Dans les Settings sur GitLab, les variables qui DOIVENT être changées sont :  
- CHROMATIC_TOKEN, token fourni par chromatic  
- SONAR_TOKEN, token fourni par SonarQube  

Pour SonarQube, il y a aussi la projectKey à changer dans sonar-project.properties par celle du projet sur https://quality.cross-systems.ch/projects : la clé se trouve dans l'onglet "Project Information".  
Pour OSV scanner, voici la documentation qui peut être amenée à changer :  https://statics.teams.cdn.office.net/evergreen-assets/safelinks/1/atp-safelinks.html  
