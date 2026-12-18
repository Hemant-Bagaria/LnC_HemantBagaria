# Team Secrets Vault

CLI application in Java 17. Layers: CLI menu -> services -> repositories -> MySQL.
Files are grouped by layer (`cli`, `service`, `model`, `config`, `exception`).

## Run
    mvn compile exec:java

## Test
    mvn test

## What exists so far
- Menu tree for every screen in the project document
- Service interfaces the menus need, wired in `config/AppConfig`
- Placeholder services in `service/placeholder` (each is deleted by the PR that builds the real one)
- `DevelopmentAuthService` lets you sign up and log in. It is NOT secure and is replaced by the authentication PR.
