Durante las pull request podremos ver el resultado de los diferentes github actions de integración continua, la pull request sólo podrá ser aceptada si todos marcan positivo ( ✔️ - Check verde). En caso de que sea marcado en negativo ( ❌ - Aspa roja) en algún action y se quiera aprobar y mergear la pull request, se deberá añadir un comentario explicando por qué sale esa marca negativa y por qué se realiza aún así la pull request. Si fuese necesario, se crearía una nueva Issue en donde solucionar dicho problema.

## Listado de Workflows implementados en el proyecto: 

**Commits Syntax Checker:** Cuando se realiza una pull request comprueba que todos los commits tienen un nombre acorde a Conventional Commits.

**Python Lint:** Cuando se realiza una pull request comprueba que todo el código sigue los estándares python para evitar malos olores.

**Run tests:** Cuando se realiza una pull request lanza todos los tests con pytest para comprobar que todos pasan.

**Upload coverage test results to Coveralls:** Cuando se realiza una pull request lanza todos los tests con pytest y sube los datos del coverage a coverall, mostrándonos además si ha subido o bajado.

**Codacy CI:** Cuando se realiza una pull request sube el código a Codacy para que lo analice y nos muestre cualquier problema que encuentre en el código.