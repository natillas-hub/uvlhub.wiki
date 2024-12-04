* **Rama principal (main):** Contiene una versión estable del proyecto, siendo que sólo se fusiona código aprobado tras revisiones y pruebas. No se permiten commits directos; todas las contribuciones deben pasar por revisión.

* **Rama de desarrollo (develop):** Integra nuevas funcionalidades antes de fusionarlas en main mediante un pull request. Sirve para pruebas e integración de contribuciones.

* **Ramas de funcionalidad (feat/issueId):** Se crea una rama por nueva funcionalidad a partir de develop. Cada funcionalidad se desarrolla de forma aislada y luego se fusiona en develop mediante un pull request tras ser revisada.

* **Ramas de hotfix (fix/issueId):** Corrigen problemas de funcionalidades previamente realizadas. Se crean a partir de develop y luego se fusionan de vuelta mediante un pull request tras ser revisada.

* **Eliminación de ramas:** Las ramas (feat, fix) se eliminan tras fusionarse sólo si su isssue se da como cerrada, todo para mantener el repositorio limpio.