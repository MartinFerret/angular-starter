# Starter Angular Template

This project is a starter kit for Angular applications, generated with [Angular CLI](https://github.com/angular/angular-cli).  
It provides a complete development environment with code quality tools, testing setup, mocking utilities, Storybook, and CI/CD configuration.

---

## Technology Stack

- Angular 19.2.5+ with server-side rendering (SSR)
- Express for SSR
- RxJS and Zone.js
- Storybook 9 for UI component documentation
- Playwright for end-to-end testing
- Karma and Jasmine for unit testing
- ESLint and Prettier for code quality and formatting
- Angular in-memory-web-api for runtime mock API
- Chromatic for Storybook visual testing
- SonarQube integration for code analysis
- OSV Scanner for dependency vulnerability scanning

---

## Available Scripts

Run with `npm run <script>`:

- `start` → run Angular dev server
- `build` → build Angular app
- `watch` → build in watch mode (development)
- `test` → run unit tests (Karma + Jasmine)
- `storybook` → launch Storybook locally
- `build-storybook` → build static Storybook
- `lint` → run ESLint
- `serve:ssr:StarterAngularTemplate` → serve Angular SSR build

---

## Prettier Configuration in IntelliJ

1. Go to `File > Settings > Languages & Frameworks > Javascript > Prettier`
2. Enable Manual Prettier configuration
3. Set the Prettier package to:  
   `~/<project-folder>/node_modules/prettier`
4. Enable "Run on save"
5. Apply/OK

---

## ESLint Configuration in IntelliJ

1. Go to `File > Settings > Languages & Frameworks > Javascript > Code Quality Tools > ESLint`
2. Select Automatic ESLint configuration
3. Enable "Run ESLint --fix on save"
4. Apply/OK

---

## Angular In-Memory Web API

This project uses [angular-in-memory-web-api](https://github.com/angular/angular/tree/main/packages/misc/angular-in-memory-web-api) to mock backend data.

- Create a service `InMemoryDataService` implementing `InMemoryDbService`
- Implement at least one function `createDb()`, for example:

### Register in `app.config.ts`

```ts
importProvidersFrom(HttpClientInMemoryWebApiModule.forRoot(InMemoryDataService))
```

#### Key Points
- Data is persisted in memory during runtime and intercepts all HTTP requests
- Database resets between tests
- Default response delay: 500ms (configurable)
- `responseInterceptor` can be implemented for advanced response customization

**Important:** disable the mock API in production builds.

#### CI/CD Pipeline
The GitLab CI pipeline runs seven jobs:
- Build (Angular build with `--configuration=production`)
- Lint (ESLint)
- Unit tests (Karma + Jasmine, ChromeHeadless)
- End-to-end tests (Playwright)
- SonarQube analysis
- Chromatic (Storybook visual testing)

#### Variables Defined in .gitlab-ci.yml
- `ANGULAR_CLI_VERSION` → Angular CLI version (default: 19.2.5)
- `PLAYWRIGHT_IMAGE` → Docker image for Playwright (default: mcr.microsoft.com/playwright:v1.44.1-jammy)
- `BUILD_ENV` → Build environment (default: production)

#### GitLab Settings → Required Variables
- `CHROMATIC_TOKEN` → Chromatic project token
- `SONAR_TOKEN` → SonarQube token

#### SonarQube Setup
Update `sonar-project.properties` with the correct projectKey from:
https://quality.cross-systems.ch/projects

Project Structure
```pgsql
Copier le code
starter-angular-template/
├── src/                
├── .gitlab-ci.yml      
├── sonar-project.properties
├── package.json
└── README.md
```

#### Summary
This starter kit provides:
- Angular 19.2.5 with SSR support
- Code quality tools (Prettier, ESLint, SonarQube)
- Unit and end-to-end testing (Karma + Playwright)
- Mock API with in-memory database
- Storybook with Chromatic integration
- Secure CI/CD pipeline with OSV dependency scanning

It is a complete foundation for building, testing, and deploying modern Angular applications.



