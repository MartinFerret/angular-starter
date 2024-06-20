# StarterAngularTemplate

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.0.1.

## Prettier

Sur Intellij, aller dans File -> Settings -> Languages & Frameworks -> Javascript -> Prettier, puis cocher "Manual Prettier configuration".
Ensuite dans "Prettier Package" sélectionner dans node_modules le dossier de prettier tel que "~\<adresse dossier>\<nom du projet>\node_modules\prettier", et enfin cocher "Run on save", et puis "OK"/"Apply".

## ESLint

Sur Intellij, aller dans File -> Settings -> Languages & Frameworks -> Javascript -> Code Quality Tools -> ESLint, puis cocher "Automatic ESLint configuration" et "Run ESLint --fix on save", et puis "OK"/"Apply".

## Angular in-memory-web-api

Lien vers repo : https://github.com/angular/angular/tree/main/packages/misc/angular-in-memory-web-api  
in-memory-web-api fait persister les données et les rend modifiables au runtime contrairement à json-server.  
Aussi, vu qu'il est implémenté via un service dans l'application, il est lancé avec elle et ne requiert pas non plus de lancer un mock server par dessus l'application.


Utilisation d'in-memory-web-api :  
Générer un service 'InMemoryDataService' qui implement 'InMemoryDbService'. Ce service doit contenir au moins une fonction : createDb().  
Cette fonction doit retourner tout les éléments qui serviront à la mock database. Si elle retourne des éléments extraits d'un json, elle doit être marquée 'async'. Par exemple :  
async createDb() { return { myElements, randomElements }; }  
Ensuite dans 'app.config.ts', dans l'array des 'providers' de 'ApplicationConfig', ajouter : 'importProvidersFrom(HttpClientInMemoryWebApiModule.forRoot(InMemoryDataService))'.  
Le service passé en paramètre est le service qui implement 'InMemoryDbService'.


ATTENTION : Bien penser plus tard à mettre une condition pour ne pas utiliser l'api mock en prod.


Pour une utilisation basique c'est tout. Le mock API se charge d'intercepter toute requête sortante, modifier les collections en mémoire, et retourner une réponse.  
La mock db est reset entre chaque test pour éviter leurs contamination.  
La mock db inclue aussi par défaut un délai de 500 ms qui peut être changé à souhait dans la config.  


Il est aussi possible d'inclure un intercepteur :  
responseInterceptor(responseOptions: ResponseOptions, requestInfo: RequestInfo) { }  
ResponseOptions et RequestInfo sont à importés de 'angular-in-memory-web-api'. requestInfo est la requête entrante et responseOptions la requête sortante.  
En utilisant requestInfo.collectionName on peut récupérer l'endpoint spécifique de la requête, et avec requestInfo.method le type de requête.  
En reprenant l'exemple plus tôt de 'async createDb() { return { myElements, randomElements }; }' on pourrait avoir :  
responseInterceptor(responseOptions: ResponseOptions, requestInfo: RequestInfo) {  
if (requestInfo.collection === 'myElements' && requestInfo.method.toLowerCase() === 'post') {  responseOptions.body === requestInfo.collections; }  
return responseOptions; }  
Cette exemple va intercepter toute requête sortante, puis si la requête est sur l'endpoint de 'myElements' et de type 'post', la réponse sera la collection en mémoire de 'myElements'.
Si la mock db commence avec 3 éléments, après le post et l'ajout d'un 4eme élément, la collection de 'myElements' contiendra 4 éléments et les retournera.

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

